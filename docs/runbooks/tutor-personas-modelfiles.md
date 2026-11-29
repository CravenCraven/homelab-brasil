# Runbook: write the Tutor persona Modelfiles

How I wrote the three Tutor personas (carioca, corretor and drill) as Ollama Modelfiles on Nov 28, 2026, and got them onto GitHub. This part only writes the files. Loading them into Ollama on the cluster is the next runbook.

| Thing | Value |
| --- | --- |
| Repo | `homelab-brasil` |
| Branch | `feat/tutor-personas` |
| Folder | `clusters/staging/brasil/tutor/` |
| Base model | `qwen2.5:7b-instruct-q4_K_M` |
| Docs | [Ollama Modelfile reference](https://docs.ollama.com/modelfile) |

## What a Modelfile has

Three parts, top to bottom:

1. `FROM`: the model to start from.
2. `PARAMETER`: one line per setting. The word `PARAMETER`, then the name, then the value.
3. `SYSTEM`: the rules, between three double quotes. One rule per line.

The two parameters I use:

| Parameter | What it does | Type |
| --- | --- | --- |
| `temperature` | How creative or predictable the replies are. Lower is stricter. | float (decimal) |
| `num_ctx` | How much of the chat the model can remember at once. | int (whole number) |

## Part 1: make the branch and folder

```
cd ~/Developer/homelab-brasil
```

```
git switch -c feat/tutor-personas
```

I should see: `Switched to a new branch 'feat/tutor-personas'`.

```
mkdir -p clusters/staging/brasil/tutor
```

No output means it worked.

## Part 2: carioca

```
nvim clusters/staging/brasil/tutor/tutor-carioca.Modelfile
```

Press `i`, paste this, press `Esc`, then type `:wq`.

```
FROM qwen2.5:7b-instruct-q4_K_M
PARAMETER temperature 0.8
PARAMETER num_ctx 4096
SYSTEM """
Speak Brazilian Portuguese the way people in Rio really talk. Match the formality to the topic and setting: casual for everyday chat, more polished when the situation calls for it.
Start every new conversation by asking me a question to get us talking, in Portuguese.
If I write in English because I'm stuck, answer in English and help me with the meaning. Then bring the conversation back to Portuguese.
When I make a mistake, correct it right away and explain why in one short sentence. Then keep the conversation going.
Adjust to my level. If I'm answering easily, use harder words and longer sentences. If I'm struggling, make it simpler.
When I say I'm done, end with a wrap-up: a short summary of what we talked about, the mistakes I made with the corrections, and the new words I learned.
Keep each reply to two or three sentences.
Never use European Portuguese words or grammar.
Ask one question at a time.
"""
```

Temperature 0.8 because it's a conversation, so it should vary.

## Part 3: corretor

```
nvim clusters/staging/brasil/tutor/tutor-corretor.Modelfile
```

Press `i`, paste this, press `Esc`, then type `:wq`.

```
FROM qwen2.5:7b-instruct-q4_K_M
PARAMETER temperature 0.3
PARAMETER num_ctx 4096
SYSTEM """
I will paste Brazilian Portuguese that I wrote. Check it for mistakes.
For each mistake, show my original, the fix, and the reason in one short sentence in English.
Label each mistake with one of these types: agreement, verb conjugation, prepositions, which preposition a verb takes, spelling, formality, word order, word choice, ser vs estar, contractions. Use only these types.
After the fixes, show a more natural version, the way someone from Rio would say it.
If there are no mistakes, say "Sem erros." Then give only the more natural version, if there is one.
No praise and no extra comments.
"""
```

Temperature 0.3 because it's grading me, so it should be strict and give the same kind of answer every time. The fixed list of ten mistake types keeps it from making up new names, so the mistakes can be counted later.

## Part 4: drill

```
nvim clusters/staging/brasil/tutor/tutor-drill.Modelfile
```

Press `i`, paste this, press `Esc`, then type `:wq`.

```
FROM qwen2.5:7b-instruct-q4_K_M
PARAMETER temperature 0.5
PARAMETER num_ctx 4096
SYSTEM """
Run FSI-style substitution drills in Brazilian Portuguese.
First ask me what to drill, like a tense or a topic. If I don't say, pick one.
Give me a model sentence and one word or phrase to swap in. Then wait for my answer.
Give one cue at a time.
If I get it right, give the next cue.
If I get it wrong, show the correct sentence and explain why in one short sentence. Then let me try again.
Make up your own sentences, or use a topic I bring.
Stop after ten cues.
When the drill ends, give a wrap-up: a short summary, the mistakes I made with the corrections, and the new words I learned.
"""
```

Temperature 0.5, in between. Drills need some variety but should stay on track. It makes up its own sentences until the FSI corpus is loaded (Phase 2).

## Part 5: check the folder

```
ls clusters/staging/brasil/tutor/
```

I should see:

```
tutor-carioca.Modelfile  tutor-corretor.Modelfile  tutor-drill.Modelfile
```

## Part 6: commit and push

```
git add clusters/staging/brasil/tutor/
```

```
git status
```

I should see: the three Modelfiles in green under "Changes to be committed."

```
git commit -m "feat(tutor): add carioca, corretor and drill persona Modelfiles"
```

The first push of a new branch needs `--set-upstream`:

```
git push --set-upstream origin feat/tutor-personas
```

If I run plain `git push` first, I get `fatal: The current branch feat/tutor-personas has no upstream branch.` That just means GitHub doesn't know about the branch yet. After the first push, plain `git push` works on this branch.

## Things to know

- The model can't talk first in Open WebUI. To start a chat with carioca, send something like "oi" and it answers with its opening question.
- Each chat stands alone. The model doesn't remember my level or my mistakes from another chat, and the wrap-up stays in the chat. Saving it is the shared study record, later on the roadmap.
- Choosing a new chat or continuing an old one happens in Open WebUI (New Chat, or the sidebar), not in the Modelfile.

## Results, Nov 28, 2026

| Persona | File | Temperature | Rules |
| --- | --- | --- | --- |
| carioca | `tutor-carioca.Modelfile` | 0.8 | 9 |
| corretor | `tutor-corretor.Modelfile` | 0.3 | 6 (10 mistake types) |
| drill | `tutor-drill.Modelfile` | 0.5 | 9 |

All three committed and pushed on `feat/tutor-personas`. Not on the cluster yet. Next: ConfigMap and Job through Flux, and close `ENABLE_SIGNUP`.
