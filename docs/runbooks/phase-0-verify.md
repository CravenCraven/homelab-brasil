# Runbook: Phase 0, verify what's running

The checks I ran on Nov 27, 2026 to see what was actually running in my Brasil homelab. In order, with what I should see after each one. Every command here is one I ran that night. Run them on any machine that has `kubectl` and `flux` pointed at the cluster.

| Thing | Value |
| --- | --- |
| Namespace | `brasil` |
| Tutor model | `qwen2.5:7b-instruct-q4_K_M` |
| Open WebUI address | `webui.brasil.local` |
| Flux sources | `flux-system` (Brasil), `flux-system-kubecraft` |
| SOPS key secret | `flux-system/sops-age`, key `age.agekey` |
| Only thing open on the LAN | Traefik, ports 80 and 443 |

## Part 1: the nodes

```
kubectl get nodes
```

I should see: all three nodes with `Ready`.

## Part 2: Ollama speed

```
kubectl -n brasil get pods
```

I should see: a pod with `ollama` in the name, `Running`.

```
kubectl -n brasil exec -it deploy/ollama -- sh
```

I should see: a `#` prompt. I'm inside the pod now.

```
ollama list
```

I should see: `qwen2.5:7b-instruct-q4_K_M`. That's the Tutor's model.

```
ollama run qwen2.5:7b-instruct-q4_K_M --verbose
```

I should see: a `>>>` prompt. The first load can be slow. Ask it something short, like "say hello in Portuguese." After it answers, look at `eval rate`. Nov 27 it was 4.43 tokens/s (before that, 4.6).

To get out:

```
/bye
```

```
exit
```

## Part 3: Open WebUI signup and personas

```
kubectl -n brasil get deploy -o yaml | grep -A1 ENABLE_SIGNUP
```

I should see: nothing. Nothing means the setting isn't there, and the default is on. Anyone who can reach the page can make an account. (Fix is on the roadmap: close `ENABLE_SIGNUP`.)

For personas: log in to Open WebUI, go to Workspace, then Models. Nov 27 there were none.

## Part 4: Traefik hostnames

```
kubectl -n brasil get ingress
```

I should see: `musica.brasil.local`, `ollama.brasil.local` and `webui.brasil.local`.

If the browser says "This site can't be reached," that computer doesn't know where `.local` names go. Add them to the hosts file:

```
sudo nvim /etc/hosts
```

Add this line at the bottom, using the node's IP, then save with `Esc` and `:wq`:

```
192.168.1.50 webui.brasil.local musica.brasil.local ollama.brasil.local
```

I should see: the Open WebUI login page after reloading. Every computer that needs these names needs this line.

## Part 5: Flux

```
flux get sources git -A
```

I should see: both sources with `True` under READY.

```
flux get kustomizations -A
```

I should see: every kustomization `True` and "Applied revision."

```
cd ~/Developer/homelab-kubecraft
```

```
git pull
```

```
git log -1 --oneline
```

I should see: the same short commit as the kubecraft revision in the Flux output. Nov 27 both were `c4f0877`. If they match, Flux is up to date.

## Part 6: secrets made by hand

```
kubectl get secrets -A | grep -v helm.release
```

I should see: the list without Helm's release secrets. Sort it into two piles:

- Made by an operator or tool (skip): the `*-db-app`, `-ca`, `-replication`, `-server` ones (CNPG), `cnpg-system`, `kube-system` (k3s), and the alertmanager, prometheus, admission and token ones in `monitoring`.
- Made by me: everything else.

Check which of mine are in Git as SOPS files:

```
grep -rl "^sops:" ~/Developer/homelab-kubecraft ~/Developer/homelab-brasil
```

I should see: a `secret.yaml` for each of mine. Nov 27 the only one missing was `applications/applications-sheets-key`.

### Back up the age key

This key decrypts every SOPS file. If it's only on the cluster and the cluster dies, those secrets can't be read again.

```
kubectl -n flux-system get secret sops-age -o jsonpath='{.data.age\.agekey}' | base64 -d
```

I should see: the age key. Copy all of it into a secure note in my password manager. Do not paste it anywhere else.

```
clear
```

## Part 7: LAN audit

```
kubectl get svc -A | grep -E 'NodePort|LoadBalancer'
```

I should see: only `traefik`, LoadBalancer, on 80 and 443. The two NodePorts next to it are added by k3s and go to the same Traefik.

```
kubectl get pods -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"  "}{.metadata.name}{"  "}{.spec.containers[*].ports[*].hostPort}{"\n"}{end}' | awk 'NF>=3'
```

I should see: `svclb-traefik` pods on 80 and 443 (how k3s puts Traefik on every node) and node-exporter on 9100. node-exporter's stats can be read on the LAN without a login. No secrets in there, so it's accepted. Anything else on this list is worth a look.

## Results, Nov 27, 2026

| Check | Result |
| --- | --- |
| Nodes | All three Ready |
| Ollama | 4.43 tokens/s |
| Open WebUI | Signup on, no personas |
| Hostnames | Work once the hosts line is added |
| Flux | Both sources healthy, up to date |
| Secrets | All in Git except the Sheets key; age key backed up |
| LAN | Only Traefik open; node-exporter accepted |
