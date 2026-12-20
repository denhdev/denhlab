+++
date = '2026-12-20T09:00:00-08:00'
draft = false
title = 'One Node Went Dark for Nine Days. Now There Are Three Control Planes'
tags = ['homelab', 'kubernetes', 'k3s', 'high-availability']
summary = 'rx78 lost power and took the whole control plane with it. A rebuild later, all three nodes are servers behind a shared address, and the cluster shrugs off losing one.'
+++

I went to use the cluster this weekend and nothing answered. SSH to `rx78` hung, `kubectl` hung, and the other two nodes were fine.

TLDR: `rx78` had been off for nine days, and because it was my only k3s server, the cluster had no control plane the whole time. I rebuilt it with all three nodes as servers, put the API behind a shared address with kube-vip, and pulled one out on purpose to prove it holds. Kubernetes stopped answering for about fifteen seconds.

## What happened to rx78

Nothing dramatic, it turns out. The other nodes couldn't even get an ARP reply from it, so it wasn't a service or a firewall problem. It was gone from the network. The k3s agent logs on `mkii` dated it to the evening of December 11th: a brief flicker, then "no route to host" every few seconds for nine days.

Once it was back on, its own journal told the rest. The log just stops, mid-routine, with no shutdown sequence. Memory was at 8%, load was idle, and there was nothing from the kernel. A crash leaves fingerprints and a clean shutdown leaves a trail. This left neither, and I found the machine off rather than frozen, so it lost power. Probably the barrel plug or the power strip, since the other two minis sharing the rack stayed up.

Two cheap fixes came out of that, one done and one on my list:

- **Reserved addresses** for the nodes on the router. My gateway hands out almost every address on the network by default, so I shrank its pool and pinned each node, keeping the top of the range free for anything I assign myself.
- **After Power Loss → Power On** in each node's BIOS, next time I'm at the rack. A blip should bring a node back on its own instead of leaving it off until I notice.

## The real problem

A node losing power isn't the interesting part. The interesting part is that one node losing power took the whole cluster's brain with it.

`rx78` was the only server. `mkii` and `zeta` were agents, so their pods kept running, but nothing could be scheduled, scaled or changed, and `kubectl` had nothing to talk to. Everything pointed at `rx78`'s address: my kubeconfig, the agents and Argo CD. It's the single point of failure I'd circle on a whiteboard in a class without hesitating, sitting in my own rack.

I'd never noticed, because nothing I depend on runs on this cluster yet. That's on purpose, but it also means nobody was watching.

## Why three, and not two

The obvious fix sounds like "add a second server". That's actually worse.

k3s's HA mode keeps the cluster state in embedded etcd, which only accepts writes while a majority of its members agree. With two servers the majority is two, so losing *either one* stops the control plane: twice the hardware, twice the ways to fail. Three is the smallest number that survives losing one, and it has to be three separate machines, because two VMs on the same box die together.

I have exactly three machines in the cluster, so the answer was already in the rack: make all three of them servers. Servers in k3s still run normal workloads, so I lose no capacity. The plan for the spare Z2 changes too. Whatever ends up hosting my Git and CI should live *outside* the cluster, so it isn't down whenever the cluster is.

## A shared address for the API

Three servers don't help if everything still points at one of them. The API needs an address that follows whichever server is healthy, a virtual IP.

MetalLB can't do this job. It runs *on* the cluster, so it isn't there yet when the control plane is coming up. kube-vip is built for exactly this. It runs as a DaemonSet on the control-plane nodes, elects a leader through a Kubernetes lease, and the leader holds the address with ARP. If the leader dies, another server takes it over.

I generated the manifest with kube-vip's own tool and let k3s apply it from its auto-deploy manifests folder, so it's there from the first server's first boot. The kubeconfig, the joining servers and Argo CD all point at the shared address now, and the API certificate covers it through `--tls-san`.

## The rebuild

My cluster is built with a fork of k3s-ansible, which already knows how to do HA: if the `server` group has more than one host, it initialises embedded etcd on the first and joins the rest. The change was mostly in the inventory:

- move `mkii` and `zeta` from `agent` to `server`
- set `api_endpoint` to the shared address
- add `--tls-san` for that address, and `--node-ip` for each node's IPv4 address
- copy the kube-vip manifest in with `extra_manifests`

The `--node-ip` flag fixes something that had been quietly filling the logs. My router hands out IPv6 addresses too, and the kubelet logged a "failed to validate secondaryNodeIP" error every ten seconds about one of them. Pinning each node to its IPv4 address made it go quiet.

Then I reset the cluster, updated all three nodes (two had been waiting weeks for a reboot onto a new kernel) and ran the playbook again.

## Two things that bit me

**Resetting with the new inventory.** I changed the inventory *before* running the reset playbook. Reset picks the uninstall script by group, so it treated `mkii` and `zeta` as servers and went looking for the server uninstaller, and they were still agents. It quietly did nothing on those two. Running the agent uninstaller by hand fixed it. The lesson: reset with the inventory that built the cluster, then change it.

**Three servers racing to install MetalLB.** The playbook ran the MetalLB role on every server. With one server that was fine. With three, they all applied the same manifests within a second of each other, and two of them lost the race on "AlreadyExists". Nothing was left half-installed, but the run went red. MetalLB now gets its own play that runs once, on the first server, the same way Argo CD already did. I also turned on Ansible's log file, so every run can be read back afterwards.

## Pulling the plug, on purpose

With the cluster back up, all three nodes showed `control-plane,etcd`. Then I tested it. I ran `k3s-killall.sh` on the server holding the shared address, which stops k3s and every container on the node, and watched.

- `kubectl` stopped answering for **about fifteen seconds**
- kube-vip on `mkii` took the address over, and `kubectl` carried on as if nothing had happened
- about a minute later, the cluster marked the stopped node `NotReady`, as it should

Starting it again, it rejoined and went `Ready`, and the address stayed on `mkii`. There was one quirk: killing kube-vip that abruptly left a stale copy of the address on the stopped node. It cleaned itself up as soon as kube-vip started there again, and a real power cut wouldn't leave one at all. etcd reported healthy throughout.

## An automation user

Running the playbooks meant typing my sudo password into every run, which gets old. Passwordless sudo for my own user would remove a real safeguard, because then anything that can log in as me is root.

The middle ground is a separate `ansible` user on every node, made by its own small playbook:

- passwordless sudo, in its own file under `sudoers.d`, checked with `visudo` before it's put in place
- no password at all, so it can only log in with its own SSH key
- my everyday user left exactly as it was
- one flag to remove it again

The key has a passphrase and lives in my agent, which can also confirm every use with a pop-up (`ssh-add -c`) if I want that. Playbooks run without `-K` now. A last small change gives both users a kubeconfig on every server, so I can still use `kubectl` from a node as myself.

## Where that leaves the lab

- three EliteDesk minis, all servers, on embedded etcd
- a shared API address that survived a node dying in testing
- reserved node addresses, and a DHCP pool that stays out of the way of the cluster's addresses
- an automation user, so the playbooks run unattended

One correction to the last post, too. The nodes run **Ubuntu** now, not Arch.

## What's next

- a home for Git and CI that lives *outside* the cluster, with a container registry, so apps can go from push to deploy without leaving the house
- a small UPS for the rack, because the cheapest kind of HA is not losing power in the first place
- back to CKA prep. Rebuilding this cluster from scratch with a broken node in the mix turned out to be pretty good practice
