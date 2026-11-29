# Runbook: get the Tutor personas on the cluster with Flux

How I got Flux to apply the Tutor personas ConfigMap and Job, merged the branch, and checked all three personas in Open WebUI, on Nov 28, 2026.

Before this: `tutor-personas-modelfiles.md` (the Modelfiles) and `tutor-personas-configmap-and-job.md` (the ConfigMap and the Job).

| Thing | Value |
| --- | --- |
| Repo | `homelab-brasil` |
| Branch | `feat/tutor-personas`, merged into `main` (PR #3) |
| Files changed | `clusters/staging/brasil/tutor/job.yaml`, `clusters/staging/brasil/kustomization.yaml` |
| Flux Kustomization | `brasil-apps` in `flux-system` |
| Flux watches | `main` |
| Docs | [Flux Kustomization: Controlling the apply behavior of resources](https://fluxcd.io/flux/components/kustomize/kustomizations/) |

## Why this step is needed

A Job can't be changed once it exists. When a Modelfile changes, the ConfigMap hash changes, the Job's volume changes, and Flux's apply fails. The force annotation tells Flux to delete the Job and make a new one when that happens. It only touches this one Job.

Options I didn't pick:

- `force: true` on the whole Flux Kustomization: recreates anything in Brasil that can't be updated, not just the Job.
- `ttlSecondsAfterFinished`: Kubernetes deletes the finished Job, Flux makes it again on the next check, so the personas rebuild every interval.

## Part 1: get on the branch

```
cd ~/Developer/homelab-brasil
```

```
git switch feat/tutor-personas
```

```
git status
```

I should see: `Your branch is up to date with 'origin/feat/tutor-personas'` and `nothing to commit, working tree clean`.

## Part 2: add the force annotation to the Job

Check where annotations go:

```
kubectl explain job.metadata
```

`annotations` is `map[string]string` and sits in the same list as `name`. So it lines up with `name`, and the value is text: `Enabled`, not `true`.

```
nvim clusters/staging/brasil/tutor/job.yaml
```

1. Put the cursor on the `name:` line under `metadata` and press `o` for a new line.
2. Type `annotations:`, in the same column as `name:`.
3. Press `Enter` for a new line. The key goes on its own line, 2 spaces right of the `a` in `annotations`.
4. Type `kustomize.toolkit.fluxcd.io/force: Enabled`.
5. Press `Esc`, then type `:wq`.

The top of the file should look like this:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: tutor-create-personas
  annotations:
    kustomize.toolkit.fluxcd.io/force: Enabled
spec:
```

Check it:

```
cat clusters/staging/brasil/tutor/job.yaml
```

```
kubectl kustomize clusters/staging/brasil/tutor | grep force
```

I should see: `kustomize.toolkit.fluxcd.io/force: Enabled`. (When I copied it out of the terminal it split across three lines. It's one line.)

Commit:

```
git add clusters/staging/brasil/tutor/job.yaml
```

```
git commit -m "feat(tutor): force-recreate persona Job when Modelfiles change"
```

```
git push
```

## Part 3: add the tutor folder to the Brasil kustomization

```
cat clusters/staging/brasil/kustomization.yaml
```

Every entry under `resources:` is a file. `tutor` is a folder with its own `kustomization.yaml`, so it goes in with no `.yaml` on the end.

```
nvim clusters/staging/brasil/kustomization.yaml
```

Add one line at the end of the list. The dash goes in the same column as the other dashes, then a space, then `tutor`:

```yaml
resources:
  - namespace.yaml
  - ollama.yaml
  - open-webui.yaml
  - navidrome.yaml
  - ingress.yaml
  - postgres.yaml
  - fsi-audio-pvc.yaml
  - tutor
```

Without the space (`-tutor`), YAML doesn't see a list item and gives a mapping error.

Check the whole Brasil folder still builds:

```
kubectl kustomize clusters/staging/brasil
```

I should see: a lot of YAML and no error.

Commit:

```
git add clusters/staging/brasil/kustomization.yaml
```

```
git commit -m "feat(tutor): add tutor folder to brasil kustomization"
```

```
git push
```

## Part 4: check which branch Flux watches

```
kubectl -n flux-system get gitrepository -o yaml | grep branch
```

I should see: `branch: main`. Nothing on `feat/tutor-personas` reaches the cluster until it's merged.

## Part 5: open the PR and merge it

On GitHub, open a pull request from `feat/tutor-personas` into `main`, then click **Merge pull request** and **Confirm merge**.

Mine was PR #3: https://github.com/CravenCraven/homelab-brasil/pull/3

## Part 6: tell Flux to apply it now

Find the Brasil Flux Kustomization:

```
flux get kustomizations -A
```

Mine is `brasil-apps` in `flux-system`. `REVISION` is the commit it last applied. `READY True` means the apply worked.

```
flux reconcile kustomization brasil-apps -n flux-system --with-source
```

`--with-source` pulls the latest `main` from GitHub first, then applies it.

## Part 7: check it worked

The Job:

```
kubectl -n brasil get jobs
```

I should see: `tutor-create-personas   Complete   1/1`. Mine took 2m34s.

The logs:

```
kubectl -n brasil logs job/tutor-create-personas
```

I should see this pattern three times, once per persona, each ending in `success`:

```
gathering model components
using existing layer sha256:...
using existing layer sha256:...
using existing layer sha256:...
creating new layer sha256:...
creating new layer sha256:...
writing manifest
success
```

- `using existing layer`: the base qwen model, shared by all three.
- `creating new layer`: the rules and settings from the Modelfile.
- `writing manifest`: Ollama saves which layers make up this persona's name.

The models in Ollama:

```
kubectl -n brasil exec deploy/ollama -- ollama list
```

I should see: `tutor-carioca:latest`, `tutor-corretor:latest`, `tutor-drill:latest`. Each says 4.7 GB, but they share the base layers.

## Part 8: test them in Open WebUI

Go to `webui.brasil.local` and sign in.

1. If the personas aren't in the model menu, log out and log back in.
2. Start a new chat for each persona, and pick it from the model menu at the top.
3. **Check the name at the top of the chat** before judging the answer. My first test was on plain qwen by mistake.

Tests I ran:

| Persona | What I sent | What I looked for |
| --- | --- | --- |
| carioca | `oi`, then a question about the weekend | Casual Rio Portuguese, asks a question back |
| corretor | `Eu está muito cansado porque eu trabalhou ontem até tarde.` | Fixes `está` → `estou` and `trabalhou` → `trabalhei`, with a reason for each |
| drill | `oi`, then `presente do verbo ser`, then a wrong answer on purpose (`Ela sou estudante.`) | Model sentence and a swap, one cue at a time; a wrong answer gets the fix, a reason and a retry |

The model is slow on this hardware, and the first message after switching personas takes longer while Ollama loads it.

## Things to know

- **Changing a persona now:** edit the Modelfile, commit, PR, merge. The hash changes, the force annotation makes Flux delete and recreate the Job, and the personas rebuild.
- **The annotation goes in the YAML in Git,** not on the Flux Kustomization object.
- **`Enabled` has a capital E.** Annotation values are strings.
- **The Flux docs warn against force on StatefulSets,** because recreating one can lose data.

## Results, Nov 28, 2026

| Check | Result |
| --- | --- |
| `kubectl kustomize` (tutor and brasil) | ✓ |
| PR #3 merged into `main` | ✓ |
| Job `tutor-create-personas` | Complete 1/1, 2m34s |
| `ollama list` | all three personas ✓ |
| carioca | works; said `queres` (tu form) once |
| corretor | fixed both mistakes; explained only one |
| drill | works; picked a drill without asking first; wrong answer got a label, no reason, no retry |

Fixes for those go in the Modelfiles later. Next: close `ENABLE_SIGNUP` on Open WebUI (P1-04).
