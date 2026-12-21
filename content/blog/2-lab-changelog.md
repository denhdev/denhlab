+++
date = '2026-12-20T10:00:00-08:00'
draft = false
title = 'Lab Changelog: From Ansible to GitOps'
tags = ['homelab', 'kubernetes', 'gitops', 'argocd', 'changelog']
summary = 'A running log of moving the cluster from "installed by a playbook" to "described in Git": Argo CD app of apps, SOPS and Sealed Secrets, MetalLB adopted, Longhorn for storage, a CI pipeline, the first real app, and private names with Tailscale.'
+++

A working log while the cluster moves from "installed by a playbook" to "described in Git". It follows on from [rebuilding with three control planes]({{< relref "/blog/1-three-servers" >}}). Each day gets its own section. The goal was to get the first app I actually depend on running here, and it now is.

## The plan

The rule I'm working to: **Ansible does only what Argo CD can't.** It prepares the nodes, installs k3s with kube-vip, and installs Argo CD. Everything inside the cluster after that comes from a Git repo Argo CD watches. A rebuild then becomes: run the playbook, point Argo CD at the repo, wait.

| Layer | What | Tool |
|---|---|---|
| Operating system | packages, users, node prerequisites | Ansible |
| Cluster bootstrap | k3s, kube-vip, Argo CD | Ansible |
| Everything in the cluster | MetalLB, Sealed Secrets, Longhorn, the GitLab runner, Tailscale, then apps | Argo CD, from Git |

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
- **GitLab's Secret Detection** runs on every push to the app's repo as a safety net.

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

### Power cuts, and what they found

The power went out twice while I was working, which tested the cluster better than I would have.

- **The nodes came back with the wrong DNS.** After the outage the router handed them only IPv6 DNS servers. The nodes now have their own resolver list for k3s, set by Ansible, so the cluster's DNS no longer depends on what the router feels like handing out.
- **One DNS pod is a single point of failure.** k3s runs one CoreDNS replica by default. When the node it was on lost power, name lookups went with it across a cluster that was otherwise fine. There are two replicas now, set by Ansible so a rebuild keeps them.

### A GitLab runner on the cluster

CI jobs now run as pods, through GitLab's Kubernetes executor. The part I spent time on is image builds, since building a container inside a container usually means handing it far too much power.

- **BuildKit, with no Docker socket.** I'd planned on no privileged pods at all. What I settled on is privileged pods inside **user namespaces**: root in the job is an unprivileged user on the node.
- **An admission policy enforces it.** A `ValidatingAdmissionPolicy` on the runner's namespace holds job pods to those rules, so a change to the runner's config can't quietly loosen them.
- **Jobs get no service account token,** and the runner has no access outside its own namespace.

### A pipeline for the first app

Every push runs the tests and scans for secrets. On `main`, it also builds the image, pushes it to GitLab's registry, and deploys.

**Deploying is just a commit.** The last job changes one image tag in the GitOps repo, and Argo CD does the rest. CI never gets credentials for the cluster, only a key that can write to that one repo. A rollback is a `git revert`.

Things that caught me out:

- `image` is a reserved word in GitLab CI, so a job can't be called that.
- Jobs without the runner's tag sit there waiting forever.
- GitLab won't mask a variable that contains whitespace, which rules out pasting in an SSH key. Base64 gets around it.
- GitLab's secret detection reports what it finds but doesn't fail the pipeline. I made it fail.

### The first real app

It's one I built and use every day: SQLite, plus a folder of files. It runs as a single pod on a Longhorn volume, as a non-root user with a read-only root filesystem, and its secrets are sealed in Git.

**Moving the data** meant stopping the old copy, copying everything over, and comparing checksums: 5,814 files, all identical. The old copy stays where it is, untouched, until I'm sure.

**The copy was slow,** at 3–4 MB/s. I blamed Longhorn for writing everything three times. The real cause was duller: one node had negotiated its network link at **100 Mb/s** instead of a gigabit. Receiving the copy on another node doubled the speed. I'd made that cable myself, and pressing the connectors at both ends again with the crimper brought it back to a gigabit. Gigabit needs all eight wires and 100 Mb/s only four, so one bad contact slows a link down without breaking it. Next time I'll check the link before blaming the storage.

**Tested:** moving the pod to another node took 37 seconds, with its data intact.

### Backups that don't wait for Longhorn's

Longhorn's own backups are still waiting for somewhere to go, but the app's data couldn't. A nightly job on my workstation now copies its files and databases off the cluster, keeps 30 nights, and sends a notification if it fails.

**Tested:** I restored a copy into a throwaway container and checked the files against their fingerprints.

### A homepage

[Homepage](https://gethomepage.dev/) links to everything in the lab, with live status for each. Its config is in the GitOps repo, and its access to the cluster is read-only.

### Names and HTTPS, with Tailscale

By now I had a handful of IP addresses to remember. I wanted names and proper certificates, and nothing open to the internet.

The [Tailscale operator](https://tailscale.com/kb/1236/kubernetes-operator) does all three. An Ingress with `ingressClassName: tailscale` gives an app its own name on my tailnet and a Let's Encrypt certificate, reachable only from my devices, at home or away. It's installed by Argo CD like everything else, with its OAuth client as a sealed secret.

With that working, I took the app's address off the home network. Its Service went from `LoadBalancer` to `ClusterIP`, so Tailscale is now the only way in.

Notes for next time:

- **Check what you sealed.** My first sealed secret was perfectly valid and completely empty: the prompts had been left blank and nothing complained. The script I use now refuses blanks and tests the credentials before sealing them.
- **Certificate names are public.** Every name gets listed in the certificate transparency logs. Nobody outside the tailnet can connect, but don't put anything private in a name.
- **A commercial VPN on the same machine will fight it.** My VPN client's firewall dropped Tailscale's traffic. Allowing Tailscale's address range looked like the fix, but only because one connection was already open. Tailscale still couldn't reach its own servers until I turned that firewall off, with the VPN itself still on.
- **Short names don't work over HTTPS.** Tailscale's HTTP redirect keeps whatever host you typed, so `http://app` goes to `https://app`, which the certificate doesn't cover. I tried it and reverted it.

## Deferred

- **Longhorn backups.** Three copies on three nodes protect against a node dying, not against a mistake or losing the rack. The nightly copy covers the first app, but volume backups for everything are waiting on the Proxmox host (the Z2) coming online.
- **A domain of my own for the lab.** It would mean cert-manager and a wildcard certificate. Tailscale's names are good enough for now.

## Next

- **Proxmox on the Z2,** then Longhorn backups to it.
- **Rehearse a full rebuild** on throwaway VMs. The steps are written down, and I've tested restoring the secrets key and the app's data separately, but never the whole thing in one go.
