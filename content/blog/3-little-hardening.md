+++
date = '2026-12-21T09:00:00-08:00'
draft = false
title = 'What If My VPN Gets Hacked? A Little Zero Trust for the Homelab'
tags = ['homelab', 'kubernetes', 'security', 'tailscale', 'zero-trust']
summary = 'My apps sit behind Tailscale. So I asked what happens if someone gets past it, tested what a compromised pod could reach, and closed most of those doors.'
+++

The one app I really depend on at home now sits behind Tailscale. Nothing is open to the internet, it has a proper certificate, and only my own devices can connect. It felt finished, which is usually a good time to ask an awkward question: what if someone gets past Tailscale?

TLDR: quite a lot would have been open to them. That app's pod could reach the Kubernetes API, SSH on a node, and my router. A few small changes later, it can reach the internet and nothing else in the house. None of it needed new software.

## The road, not the lock

A VPN is easy to treat as the lock on the front door: once you're in, you're trusted. Zero trust throws that idea out. Being on the network gets you nothing by itself, and every door checks for itself.

I'm not running an enterprise, so I kept it to one sentence: **Tailscale is the road, not the lock.** Then I went looking for doors that only had the road protecting them.

## Looking before fixing

I ran a small script inside the app's pod, and had it try to connect to things it has no business talking to. I was thinking of a bug in the app that lets someone run their own code in there.

| From the app's pod | Before |
|---|---|
| Kubernetes API | open |
| Argo CD | open |
| Longhorn's dashboard, which has no login | open |
| SSH on a node | open |
| My home router | open |
| The internet | open |

None of this is a misconfiguration. It's how Kubernetes works out of the box: every pod can talk to every other pod, and out to whatever the node can reach. I teach Kubernetes, and seeing the list for my own cluster still landed differently.

## Fixing the way in

Tailscale's default policy lets every device on the network reach every other device on every port. That's friendly for getting started, and far more than I need. Mine is now one rule:

```json
"grants": [
  {"src": ["autogroup:owner"], "dst": ["tag:k8s"], "ip": ["tcp:443"]}
]
```

My own devices can open the cluster's apps over HTTPS. That's all. A phone can't poke at a laptop, and the app proxies can't start connections back to my devices.

Two more things, neither of them much work:

- **Device approval.** A new device can sign in, but it can't talk to anything until I approve it.
- **Two-factor on the identity provider.** Tailscale has no passwords of its own, so it's exactly as strong as the account you sign in with.

It's worth being honest about the limit here. Someone with full control of my admin account could rewrite that rule and approve their own devices. That's why the rest of this post isn't about Tailscale.

## Fixing the inside

[Network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) are Kubernetes' built-in firewall rules for pods, and k3s enforces them without installing anything. Here's the one for the app, with its name changed:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: my-app
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  ingress:
    - from:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: tailscale}}
          podSelector: {matchLabels: {tailscale.com/parent-resource: my-app}}
      ports: [{port: 3000}]
  egress:
    - to:
        - namespaceSelector: {matchLabels: {kubernetes.io/metadata.name: kube-system}}
          podSelector: {matchLabels: {k8s-app: kube-dns}}
      ports: [{port: 53, protocol: UDP}, {port: 53, protocol: TCP}]
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except: [10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, 169.254.0.0/16, 100.64.0.0/10]
```

In plain words:

- **In:** only its own Tailscale proxy may connect. (The real one also lets my dashboard check that it's up.)
- **Out:** name lookups, and the internet, because the app fetches things by URL.
- **Not out:** any private address. That one `except` line covers the cluster, the nodes, the router and the rest of the house.

The last range on it, `100.64.0.0/10`, is the one Tailscale uses, and it's easy to forget.

My dashboard got the same treatment with a shorter list: the Kubernetes API and the three things it checks. Longhorn's dashboard got the shortest policy of all, which lets nobody in. When I want it, `kubectl port-forward` still works, because that goes through the Kubernetes API and asks who I am.

## Checking it worked

Same script, same pod:

| From the app's pod | Before | After |
|---|---|---|
| Kubernetes API | open | blocked |
| Argo CD | open | blocked |
| Longhorn's dashboard | open | blocked |
| SSH on a node | open | blocked |
| My home router | open | blocked |
| The internet | open | open |

I also checked everything that was supposed to keep working: the pages, health checks, dashboard status, storage and the nightly backup. A policy that's too tight tends to break something quiet that you notice a week later.

## Things worth writing down

- **Test before as well as after.** My first run said some doors were already blocked. They weren't. The app was refusing the hostname I'd used, which looks the same as a firewall if you only check for failure. Testing the bare connection told the truth.
- **A load balancer can hide who's calling.** By default, traffic through a `LoadBalancer` service can arrive with a node's address instead of the visitor's, so a rule about "my home network" doesn't mean what you think. `externalTrafficPolicy: Local` keeps the real address.
- **Use up your default passwords.** Argo CD creates an admin password at install and keeps it in a Secret. Change it, check the old one is refused, then delete the Secret.
- **Keep a spare way in.** Tightening things is also how you lock yourself out. I set up a second admin login that doesn't depend on the first, for emergencies only.

## What it doesn't solve

If someone breaks into the app, they still have the app and its data. Network policies limit how far they get from there, which isn't the same as keeping them out. The app's own login still has to do its job.

The laptop I run all this from matters more than any policy, too. Whoever holds the admin's machine doesn't need to break anything.

Still, asking "and then what?" was a good trade. The cluster is going from one wall with everything behind it to several small rooms, and the rules for each room are files in Git.
