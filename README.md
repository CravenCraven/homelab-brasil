# Laboratório Brasil

[![validate](https://github.com/CravenCraven/homelab-brasil/actions/workflows/validate.yaml/badge.svg)](https://github.com/CravenCraven/homelab-brasil/actions/workflows/validate.yaml)
![k3s](https://img.shields.io/badge/k3s-3%20nodes-ffc61c?logo=k3s)
![Flux](https://img.shields.io/badge/GitOps-Flux-5468ff?logo=flux)
![status](https://img.shields.io/badge/status-staging-orange)

A self-hosted Brazilian Portuguese learning platform running on a three-node k3s cluster at home. Flux watches this repo, so a `git push` is the deploy.

It's also my DevOps portfolio. Everything here is real, runs on hardware I already owned, and has broken at least once.

Live demo: [projectpattie.com/brasil/demo](https://projectpattie.com/brasil/demo/) · Build log: [projectpattie.com](https://projectpattie.com)

---

## Contents

- [Why this exists](#why-this-exists)
- [Platform](#platform)
- [Cluster](#cluster)
- [Stack](#stack)
- [How a change gets deployed](#how-a-change-gets-deployed)
- [Design decisions](#design-decisions)
- [Repo layout](#repo-layout)
- [Getting started](#getting-started)
- [Operations](#operations)
- [Security](#security)
- [Roadmap](#roadmap)
- [Write-ups](#write-ups)

---

## Why this exists

I wanted one place to learn Brazilian Portuguese from beginner to fluent, and a real reason to learn Linux, containers, Kubernetes, GitOps and observability.

The rule: **no new infrastructure unless the app needs it.** Every tool in this repo is here because something in the platform asked for it.

---

## Platform

Nine tiles, same as the [demo page](https://projectpattie.com/brasil/demo/). The full plan, with every row and its status, is on the demo page too.

| # | Tile | Group | What it does | Built with | Status |
|---|---|---|---|---|---|
| 01 | Tutor | Aprender | Conversation practice against a local 7B model, with three personas: carioca to talk with, corretor to check my writing, drill to quiz me | Open WebUI + Ollama, Modelfiles loaded by a Job | Running |
| 02 | Coach | Aprender | Writing correction with typed error kinds | Python CLI + Pydantic | Planned |
| 03 | Fichas | Aprender | Flashcard decks from the corpus, with audio | Anki export | Planned |
| 04 | Gíria | Aprender | Carioca slang database, fed by Coach | CloudNativePG | Planned |
| 05 | Música | Mídia | Samba, MPB, choro. Public at [musica.projectpattie.com](https://musica.projectpattie.com) behind a login | Navidrome + Cloudflare Tunnel | Running |
| 06 | Livros | Mídia | Podcasts and audiobooks | Audiobookshelf | Planned |
| 07 | Vídeo | Mídia | Films, with transcript breakdown tooling | Jellyfin | Planned |
| 08 | Grafana | Infra | Brasil dashboards for node and pod metrics | The KubeCraft lab's Grafana (shared, no second stack) | Planned |
| 09 | Ollama | Infra | CPU inference, 20Gi limit, measured 4.43 tok/s | qwen2.5 7b q4_K_M | Running |

---

## Cluster

Three laptops on a shelf.

| Node | Machine | Role | Arch | OS | Label |
|---|---|---|---|---|---|
| `craventhegreat` | MacBook Pro 2018, 16 GB RAM | Control plane | amd64 | Ubuntu 24.04 | `workload=light` |
| `dell-node` | Dell Latitude, 32 GB RAM, 512 GB | Heavy worker | amd64 | Fedora 43 | `workload=heavy` |
| `biggie-smalls` | MacBook Air M2, 16 GB RAM | Compute worker | arm64 | Fedora Asahi Remix 44 | `workload=compute` |

```mermaid
flowchart TB
  R[Router] --> S[Gigabit switch]
  S --> CP["craventhegreat<br/>MacBook Pro 2018<br/>control plane"]
  S --> D["dell-node<br/>Dell Latitude<br/>heavy worker"]
  S --> M["biggie-smalls<br/>MacBook Air M2<br/>compute worker"]
```

---

## Stack

### Running today

| Tool | Job |
|---|---|
| k3s | Kubernetes on bare metal, flannel VXLAN networking |
| Flux | GitOps, pulls this repo and applies it |
| Kustomize | Builds the manifests, built into Flux |
| Traefik | Ingress, ships with k3s |
| local-path | Storage, ships with k3s |
| Ollama | Local LLM inference on `dell-node` |
| Open WebUI | Chat front end for Ollama |
| Navidrome | Music server |
| CloudNativePG | Postgres operator, installed by Flux from its Helm chart. Runs `corpus-db` |
| SOPS + age | Encrypted secrets committed to Git. Flux decrypts them on the cluster |
| cloudflared | Cloudflare Tunnel for Música, so no router ports are open |
| GitHub Actions | Lints the YAML and builds the Brasil manifests on every push and PR |

### Planned

| Tool | Job | Why it's next |
|---|---|---|
| Grafana dashboards | Brasil dashboards in the KubeCraft lab's Grafana | Tile 08, and I want to see the Dell under load |
| Terraform + AKS | Same platform in Azure | Prove it runs in the cloud, then tear it down |

### Built here

| Project | What it is | Status |
|---|---|---|
| `fsi-scraper` | Corpus pipeline, ruff + pytest. Runs as a weekly CronJob on the cluster and loads into `corpus-db` | Running |
| Tutor personas | Three Modelfiles. A Job runs `ollama create` for each one | Running |
| `coach` | Python CLI, typed corrections via Pydantic | Planned |
| Portal | My own daily start page at brasil.projectpattie.com | Planned |
| Demo page | [projectpattie.com/brasil/demo](https://projectpattie.com/brasil/demo/), lives in the website repo | Live |

---

## How a change gets deployed

```mermaid
flowchart LR
  A[Edit YAML on my Mac] --> B[git push]
  B --> C[GitHub Actions: validate]
  C --> D[main]
  D -->|Flux pulls| E[flux-system]
  E -->|kustomize build + apply| F[k3s cluster]
```

Nobody runs `kubectl apply` by hand. If it isn't in `main`, it isn't in the cluster.

Flux has two Kustomizations here:

- `flux-system` applies `clusters/staging`
- `brasil-apps` applies `apps/staging` and decrypts the SOPS secrets with the `sops-age` key

This Flux instance also watches a second repo, [`homelab-kubecraft`](https://github.com/CravenCraven/homelab-kubecraft), through `clusters/staging/kubecraft.yaml`. Course work and Brasil share the cluster but not the repo.

---

## Design decisions

| Decision | Why | Trade-off |
|---|---|---|
| **Flux, not Argo CD** | Pull-based, no UI to secure, and it's what the KubeCraft course teaches | No built-in web dashboard |
| **k3s, not full Kubernetes** | One binary, runs on laptops, ships with Traefik and local-path | Fewer knobs than kubeadm |
| **local-path storage for now** | Zero setup, fast on local disks | Volumes are tied to one node and can't be resized. Shared storage is on the roadmap |
| **Ollama on `dell-node`** | It has the RAM. A 7B model needs about 20 GiB with headroom | CPU only, 4.43 tokens per second |
| **SOPS + age, not Sealed Secrets** | One tool for the whole repo. Encrypted files live in Git next to everything else | The age key is the one thing I can't lose. It's backed up off the cluster |
| **One Postgres instance, no replicas** | `local-path` pins a volume to one node, so replicas don't buy anything | If `dell-node` goes down, so does the database |
| **CloudNativePG from its Helm chart** | Flux installs and upgrades it with a HelmRelease | One more Flux object to watch |
| **Force annotation on the persona Job** | A Job can't be changed once it exists. `kustomize.toolkit.fluxcd.io/force: Enabled` lets Flux recreate just that Job when a Modelfile changes | The Job reruns on every persona change |
| **Música's own Cloudflare Tunnel** | Keeps Brasil and the KubeCraft lab separate | A second tunnel to manage |
| **Monitoring in the KubeCraft Grafana** | No second Prometheus stack on the same cluster | Brasil depends on the KubeCraft lab for metrics |
| **Node labels, not node names** | `workload=heavy` survives a rebuild, a hostname might not | One more thing to set when joining a node |
| **`strategy: Recreate` for Ollama** | Two copies of a 20 GiB model can't fit at once during a rolling update | A few seconds of downtime on each update |
| **Monorepo layout (in progress)** | `base` plus overlays means staging and production share one definition | Bigger move up front |
| **Separate repo for course work** | Keeps Brasil history clean | Two Flux sources to watch |

---

## Repo layout

### Today

```
.github/workflows/validate.yaml   # CI: lint and build the manifests
.sops.yaml                        # which files SOPS encrypts, and with which age key
apps/
├── base/
│   ├── cloudflared/              # Música's tunnel: namespace, config, encrypted creds, deployment
│   └── fsi-scraper/              # the weekly scraper CronJob
└── staging/                      # what brasil-apps applies
clusters/
└── staging/
    ├── flux-system/              # Flux itself, generated by flux bootstrap
    ├── apps.yaml                 # the brasil-apps Kustomization, with SOPS decryption
    ├── cnpg-system/              # CloudNativePG from its Helm chart
    ├── brasil/
    │   ├── namespace.yaml
    │   ├── ingress.yaml
    │   ├── navidrome.yaml
    │   ├── ollama.yaml
    │   ├── open-webui.yaml
    │   ├── postgres.yaml         # corpus-db
    │   ├── fsi-audio-pvc.yaml    # the scraper's download volume
    │   ├── tutor/                # three Modelfiles and the Job that loads them
    │   └── kustomization.yaml
    └── kubecraft.yaml            # points Flux at the kubecraft repo
docs/
├── roadmap.md
├── runbooks/                     # how I ran it, how to check it, what to do when it breaks
└── tiles/                        # tile write-ups
```

### Target

```
apps/
├── base/             # navidrome, ollama, open-webui, tutor (cloudflared and fsi-scraper are already here)
├── staging/
└── production/
infrastructure/
├── base/             # ingress, cnpg
├── staging/
└── production/
clusters/
├── staging/          # Flux Kustomizations
└── production/
```

Apps move one at a time so Flux never sees a missing file and deletes something that was running.

---

## Getting started

### Prerequisites

- SSH access to the nodes (`ssh dell`, `ssh biggie`)
- `kubectl` with a kubeconfig for the cluster
- [`flux` CLI](https://fluxcd.io/flux/installation/)
- `git` and a GitHub token with repo access (for bootstrap only)

### Check the cluster

```bash
kubectl get nodes -o wide
flux get sources git -A
flux get kustomizations -A
kubectl get pods -n brasil -o wide
```

### Deploy a change

```bash
git add <file>
git commit -m "feat(brasil): <what changed>"
git push origin main
flux reconcile kustomization flux-system --with-source   # optional, skips the wait
flux reconcile kustomization brasil-apps -n flux-system --with-source   # same, for apps/
```

### Rebuild from zero

1. Install k3s on the control plane, then join the workers.
2. Label the nodes:
```bash
   kubectl label node craventhegreat workload=light
   kubectl label node dell-node workload=heavy
   kubectl label node biggie-smalls workload=compute
```
3. Bootstrap Flux:
```bash
   flux bootstrap github \
     --owner=CravenCraven \
     --repository=homelab-brasil \
     --branch=main \
     --path=clusters/staging \
     --personal
```
4. Give Flux the age key so `brasil-apps` can decrypt the secrets. The key is backed up off the cluster:
```bash
   cat age.agekey | kubectl create secret generic sops-age \
     --namespace=flux-system \
     --from-file=age.agekey=/dev/stdin
```

---

## Operations

### If a node goes down

| Node | What stops | What to do |
|---|---|---|
| `craventhegreat` | The API. Running pods keep going, but nothing new gets scheduled | Bring it back. It's the only control plane |
| `dell-node` | Ollama, Open WebUI, Navidrome, `corpus-db`, the scraper | Their volumes live on this disk, so they wait for it. Nothing moves elsewhere |
| `biggie-smalls` | Only pods labeled `workload=compute` | Low impact today |

### Backups

**Current state: volumes have no backups.** They live only on `dell-node`'s disk.

The SOPS age key is backed up in my password manager. A second place is still to do.

Planned: CloudNativePG backups with a tested restore, and a backup target for volume copies (a 2 TB drive, object storage, or both).

### Known issues

| Issue | Impact | Fix |
|---|---|---|
| Sign-up is open on Open WebUI | Anyone on the home network can make an account | Turn it off. It's a saved setting, so the env var alone may not do it |
| `.brasil.local` names aren't in any real DNS | Each computer needs a line in `/etc/hosts` | Fine for now |
| `fsi-scraper load` doesn't apply the schema | I applied `db/schema.sql` by hand for the first load | Make `load` apply it |
| Single control plane | No HA | Accepted for a homelab |

---

## Security

| Area | Today | Planned |
|---|---|---|
| Secrets | Encrypted with SOPS + age and committed (the tunnel credentials). Flux decrypts them on the cluster | Grafana admin password rotated and committed encrypted |
| Exposure | Música is public through its own Cloudflare Tunnel, behind Cloudflare Access, with no router ports open. Everything else is home network only, through Traefik on 80 and 443. No app has its own NodePort | More tiles go public the same way, each behind a login. Ollama's API is never exposed directly |
| Cluster access | kubeconfig on my Mac, SSH keys to each node | |
| Git access | Flux reads the repo over HTTPS | Deploy key |
| Workloads | Pinned image tags | Non-root, read-only filesystems, dropped capabilities, resource limits on every app |
| Login | Each app has its own. Música's demo user can't change its password | Close Open WebUI sign-up. Authentik SSO (v2) |

---

## Roadmap

Same roadmap as the [demo page](https://projectpattie.com/brasil/demo/). The demo page has every row and its status. Each phase ends with a capstone, one thing that proves the phase works end to end.

Done so far: 24 of 196 rows (Nov 28, 2026). Dropped rows aren't counted.

| Phase | Capstone | Done |
|---|---|---|
| 00 · Verify what is running | One-page status, every Unknown resolved | 12/17 |
| 01 · Infra and Portal | Música public on its own tunnel with login, over TLS | 3/22 |
| 02 · Corpus: the scraper | fsi-scraper as a CronJob on the cluster, counts match the Mac | 6/18 |
| 03 · Portal and Forgejo | Portal shows live pod status and real node metrics | 0/12 |
| 04 · Homelab Advanced | Architecture doc; biggie-smalls cleanly removed | 0/8 |
| 05 · AI homelab management | One real PR to homelab-brasil reviewed by the agent before Flux applies it | 0/3 |
| 06 · Corpus: Programmatic course | Full 48-unit run with verified counts by kind | 0/11 |
| 07 · Fichas | An Anki deck with audio, built from the corpus, that you study from | 0/7 |
| 08 · Gíria and Cloud | Gíria live with Palavra do dia from the DB; tested CNPG restore; portal on AKS | 0/22 |
| 09 · CI/CD | A release that builds, scans, pushes to GHCR, opens its own PR | 1/19 |
| 10 · Coach and Tutor | A Coach correction lands in the record and changes the next drill | 1/21 |
| 11 · More sources | A second source family parsed into the same tables | 1/5 |
| 12 · Pronúncia | Hear it, record it, compare | 0/7 |
| 13 · Mídia | A clip playing with its aligned transcript, linked to the corpus | 0/17 |
| 14 · Brasil | — | 0/3 |
| Main capstone | The portal live with real data, every tile feeding the next, and a demo login anyone can try | 0/4 |

**Across all phases**

| Track | Capstone |
|---|---|
| Security | The public demo login holds up under a security review |
| Backups | Lose a disk, restore the database, and everything comes back |

---

## Write-ups

Posts about building this cluster, on [projectpattie.com](https://projectpattie.com):

- [Joining the Dell as a k3s worker node](https://projectpattie.com/blog/joining-the-dell-as-a-k3s-worker-node/)
- [Setting Up GitOps with Flux](https://projectpattie.com/blog/setting-up-gitops-with-flux/)
- [Why Won't My LoadBalancer Load Balance Anything?](https://projectpattie.com/blog/why-wont-my-loadbalancer-load-balance/)
- [Where Does the Grafana Password Actually Come From?](https://projectpattie.com/blog/where-does-the-grafana-password-come-from/)
- [My demo page was beautiful. It just wasn't true anymore.](https://projectpattie.com/blog/my-demo-page-was-beautiful/)
- [One tile down: Música is on the internet](https://projectpattie.com/blog/one-tile-down-musica-is-on-the-internet/)

Coming soon: *Joining a Fedora Laptop to k3s as a Worker Node* and *Moving Ollama to a Worker Node with Flux*.
