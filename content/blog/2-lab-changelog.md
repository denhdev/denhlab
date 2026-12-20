+++
date = '2026-12-20T10:00:00-08:00'
draft = true
title = 'Lab Changelog: From Ansible to GitOps'
tags = ['homelab', 'kubernetes', 'gitops', 'argocd', 'changelog']
summary = 'A running log of moving the cluster from "installed by a playbook" to "described in Git": Argo CD app of apps, SOPS and Sealed Secrets, MetalLB adopted, and Longhorn for storage.'
+++

A working log while the cluster moves from "installed by a playbook" to "described in Git". It follows on from [rebuilding with three control planes]({{< relref "/blog/1-three-servers" >}}). Each day gets its own section, and I’ll keep adding to it until the first app I actually depend on is running here.

## The plan

The rule I'm working to: **Ansible does only what Argo CD can't.** It prepares the nodes, installs k3s with kube-vip, and installs Argo CD. Everything inside the cluster after that comes from a Git repo Argo CD watches. A rebuild then becomes: run the playbook, point Argo CD at the repo, wait.

| Layer | What | Tool |
|---|---|---|
| Operating system | packages, users, node prerequisites | Ansible |
| Cluster bootstrap | k3s, kube-vip, Argo CD | Ansible |
| Everything in the cluster | MetalLB, Sealed Secrets, Longhorn, then apps | Argo CD, from Git |

Later, the network and a Proxmox host get their own layers, once that host exists.

## December 20

### A GitOps repo, and an app of apps

- **A new private repo on GitLab** for everything in the cluster. GitLab gives me private repos, CI and a container registry in one place for now. A self-hosted forge can come later, outside the cluster.
- **Argo CD reads it with a read-only deploy token,** scoped to that one repo.
- **One root Application,** applied by hand once per cluster, watches an `apps/` folder. Each file in there is an Application for one part of the cluster. Adding a file deploys something, and removing it takes it away.

### Secrets: SOPS and Sealed Secrets

I've used External Secrets Operator with AWS at work, and I'll come back to it. For a handful of secrets at home, two smaller tools cover it:

- **Sealed Secrets** for anything the cluster needs. Seal it with `kubeseal`, commit the result, and only the controller in the cluster can unseal it.
- **SOPS with age** for the rest, starting with the one thing Sealed Secrets can't protect: its own key. The controller makes a key pair when it's installed. Rebuild the cluster without that key and every sealed secret in Git becomes unreadable. So the key is backed up, SOPS-encrypted, in the repo, and restoring it is step zero of a rebuild.
- **Key renewal is off,** so one backup keeps covering everything I seal. Rotation can be deliberate.
- **Tested:** sealed a throwaway secret (the file held only ciphertext), let the controller unseal it, then decrypted the key backup and compared it with the live key by fingerprint.
- **GitLab's Secret Detection** runs on every push as a safety net.

### MetalLB: adopted, not reinstalled

MetalLB was the one piece of the cluster still installed by Ansible. Moving it into Git without disturbing anything meant matching what was running exactly: same release manifest, same pool, same names. Argo CD then adopted the existing resources instead of recreating them, and the two LoadBalancer services kept their addresses.

One gotcha worth writing down: **MetalLB writes its own certificate** into its webhook configuration, one of its CRDs, and a Secret the manifest ships empty. Argo CD sees those as drift and, with self-heal on, would happily put them back, breaking MetalLB's webhook. Three `ignoreDifferences` rules (with `RespectIgnoreDifferences`) fix it. I checked the webhook afterwards: it accepted the real pool and rejected a deliberately bad one.

The playbook only installs MetalLB now if I set a flag. By default, it's Argo CD's.

### Longhorn for storage

The first app I want on the cluster keeps a SQLite database and its files on disk. That rules out a few things:

- **One replica only,** with a `Recreate` strategy. SQLite allows one writer, so two pods must never share the volume.
- **No NFS for the database.** SQLite's locking over NFS is a well-known way to corrupt it.
- **local-path ties the app to one node,** which is exactly what the HA rebuild was meant to avoid.

[Longhorn](https://longhorn.io/) keeps three copies of every volume, one per node, so the pod can restart on another node if its node dies.

**The nodes came first,** with a new playbook:

- iSCSI running and starting at boot (it was installed but stopped), plus NFS tools for later
- `multipathd` told to leave Longhorn's disks alone. Ubuntu runs it by default, and it will grab Longhorn's devices if you let it
- the root volume grown into the rest of the disk. Ubuntu's installer gives it about half, and Longhorn keeps its data under `/var/lib/longhorn`

**Then Longhorn itself, through Argo CD.** A few choices:

- `preUpgradeChecker.jobEnabled: false`, as Longhorn's docs say to when Argo CD installs it
- `reclaimPolicy: Retain`, so deleting a claim can't take the data with it
- not the default storage class: workloads ask for `longhorn` by name, and local-path stays the default
- server-side apply, because Longhorn's CRDs are too big for the normal kind

**Tested:** a pod on one node wrote a file to a new volume, Longhorn showed it healthy with a copy on each node, and a new pod pinned to a different node read the same file back.

## Deferred

- **Longhorn backups.** Three copies on three nodes protect against a node dying, not against a mistake or losing the rack. Backups need somewhere off the cluster, and that's waiting on the Proxmox host (the Z2) coming online with its spare drive.

## Next

- **A GitLab runner on the cluster,** with the Kubernetes executor, so CI jobs run as pods. Images get built with rootless BuildKit: no privileged pods, no Docker socket.
- **A pipeline for the first app:** test, build, push to GitLab's registry, and bump the image tag in the GitOps repo for Argo CD to roll out.
- **Then the app itself,** on Longhorn, with its data moved over carefully.
