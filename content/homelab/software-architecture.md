+++
date = '2026-11-01T00:00:00-07:00'
lastmod = '2026-12-21T10:00:00-08:00'
draft = false
title = 'Software Architecture'
weight = 1
tags = ['homelab', 'kubernetes', 'gitops']
summary = 'How the software in the lab fits together: a three-node k3s cluster described in Git, with Argo CD, Longhorn and Tailscale.'
+++

The lab is one k3s cluster on three small machines, described almost entirely in Git. Ansible builds it, Argo CD fills it, and Tailscale is how I reach it. The machines themselves are on [Current Hardware]({{< relref "/homelab/hardware" >}}).

## Layers

The rule is that **Ansible does only what Argo CD can't**. Everything that can live in the cluster's Git repo does.

| Layer | What's in it | Managed by |
|---|---|---|
| Operating system | Ubuntu Server, users, packages, disks | Ansible |
| Cluster | k3s, kube-vip, Argo CD | Ansible |
| Platform | MetalLB, Sealed Secrets, Longhorn, the Tailscale operator, a GitLab runner | Argo CD, from Git |
| Apps | A dashboard, and an app I wrote and use every day | Argo CD, from Git |

## The cluster

- **Three servers, no separate workers.** `rx78`, `mkii` and `zeta` all run the control plane with embedded etcd, and all run normal workloads too. Any one of them can go down.
- **One address for the API.** kube-vip holds a shared address that moves to a healthy node, so `kubectl` and the nodes never depend on one machine.
- **Two CoreDNS pods.** k3s runs one by default, and losing its node would take name lookups down everywhere.

How it got this way is in [One Node Went Dark for Nine Days]({{< relref "/blog/1-three-servers" >}}).

## From a push to running

```mermaid
flowchart TD
  push["git push"] --> ci["GitLab CI<br/>jobs run as pods in the cluster"]
  ci --> checks["Tests and a secret scan"]
  checks --> build["BuildKit builds the image"]
  build --> registry["GitLab registry"]
  build --> repo["GitOps repo<br/>one image tag changes"]
  repo --> argo["Argo CD"]
  argo --> cluster["The cluster"]
  registry --> cluster
```

- **Deploying is a commit.** The pipeline never gets credentials for the cluster. It changes an image tag in the GitOps repo, and Argo CD notices.
- **An app of apps.** One root Application watches a folder. Adding a file there deploys something, and removing it takes it away.
- **Git wins.** Argo CD puts back anything changed by hand, so the repo is always the truth.
- **Builds without the Docker socket.** BuildKit runs in a user namespace: root inside the job is nobody on the node, and an admission policy keeps it that way.

## Getting in

```mermaid
flowchart TD
  device["My laptop or phone"] -->|"Tailscale, HTTPS"| proxy["The app's own<br/>Tailscale proxy"]
  proxy -->|"network policy"| app["App"]
  app --> volume["Longhorn volume"]
```

- **Nothing is open to the internet.** The Tailscale operator gives each app a private name and a real certificate.
- **MetalLB** hands out addresses on the home network for the few things that still use one, such as the dashboard and Argo CD.
- **Being on the network isn't enough.** Tailscale only lets my devices through on one port, apps have their own logins where it matters, and network policies limit what the main apps can talk to. More on that in [What If My VPN Gets Hacked?]({{< relref "/blog/3-little-hardening" >}})

## Storage and backups

- **Longhorn** keeps three copies of every volume, one on each node, so an app can restart on another node with its data.
- **Volumes outlive their claims.** Deleting an app doesn't delete its data.
- **SQLite apps run one pod at a time.** Longhorn moves the volume, not the database, so there's never more than one writer.
- **A nightly copy leaves the cluster.** Three copies protect against losing a node, not against a mistake.

## Secrets

- **Sealed Secrets** for anything the cluster needs. They're encrypted before they're committed, and only the cluster can open them.
- **SOPS with age** for the one thing that can't protect itself: the Sealed Secrets key, which has to come back first after a rebuild.
- **Every push is scanned** for anything that slipped through.

## If it all went away

Run the playbooks, restore the Sealed Secrets key, give Argo CD access to its repo, and apply the root Application. Everything returns from Git except the data, which comes from the nightly copy. I've tested the key's backup and restoring the data separately, but a full rehearsal is still to come.

## Not there yet

- **Proxmox** on a separate machine, for virtual machines and somewhere to send Longhorn's own backups.
- **Monitoring.** The dashboard shows what's up right now, but nothing keeps history or wakes me up.

The day-to-day version of all this is in the [Lab Changelog]({{< relref "/blog/2-lab-changelog" >}}).
