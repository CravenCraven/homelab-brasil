# Laboratório Brasil: feature roadmap

The long-term plan for what the platform teaches. The [README](../README.md) covers the system; this file covers the product. Every row and its current status is on the roadmap on the [demo page](https://projectpattie.com/brasil/demo/).

## Modules

| Module | What it covers | Lands in | Status |
|---|---|---|---|
| Dashboard | Daily mission, continue learning, vocabulary due, current course/book/podcast, study statistics | Portal | Later |
| Course library | UT Austin, FSI and COERLL material: units and lessons, grammar notes, exercises, vocabulary, personal notes, bookmarks, external links | fsi-scraper | Running: Conversa Brasileira loads into `corpus-db` every week. Programmatic course is Phase 6 |
| Vocabulary | Word or phrase, translation, definition, example sentence, audio, difficulty, frequency, category, lesson, tags, personal notes | Fichas | Planned |
| Grammar | Present tense, past tenses, future, subjunctive, pronouns, prepositions, passive voice, connectors, common Brazilian constructions | Tutor (drill) | Planned (Phase 10) |
| Journal | Daily writing, corrections, new vocabulary, grammar learned, common mistakes, AI suggestions | Coach | Planned |
| Listening lab | Podcasts, audiobooks, radio, interviews, transcripts, slow playback, shadowing, listening quizzes, bookmarks | Livros | Planned |
| Speaking lab | Restaurant, airport, hotel, beach, doctor, office, coffee shop, bus, Uber, market, Rio street conversations. Feedback on grammar, vocabulary, pronunciation, fluency and naturalness | Whisper + Tutor | Planned (Phase 12) |
| AI tutor | Explain grammar, generate quizzes, create examples, identify recurring mistakes, adapt exercises, generate flashcards, conversation practice | Tutor | Running: three personas (carioca, corretor, drill). Tuning next |
| Reading assistant | Open an article, click a word, definition, pronunciation, examples, grammar information, save vocabulary, generate flashcards | Reading tracker | Later |
| Brazil explorer | State, city, neighborhood, then culture, history, food, music and vocabulary | | Planned (Phase 14) |
| Carioca mode | Rio pronunciation, street expressions, beach, bus and bar conversations, everyday Rio vocabulary, local etiquette | Gíria | Planned |
| Culture | Music, literature, food, football, festivals, Indigenous cultures, Afro-Brazilian history and culture, architecture, Brazilian history | | Planned (Phase 14) |
| Music and movies | Artist, album and movie pages, vocabulary, expressions, cultural context | Música, Vídeo | Planned |
| Photography | Photograph, Portuguese caption, camera settings, location, vocabulary, cultural notes, story | | Planned (Phase 14) |
| Analytics | Hours studied, vocabulary learned, books completed, listening hours, writing streak, conversation time, grammar progress | Portal | Planned (Phase 3) |

## Content rule

Course material from UT Austin and FSI is stored as links, metadata and my own notes unless its license allows more. Nothing is republished wholesale.

## Infrastructure roadmap

| Item | Status |
|---|---|
| Fix Navidrome env vars, load music | Done |
| Música public through its own Cloudflare Tunnel, behind a login | Done |
| fsi-scraper + CloudNativePG | Done: first cluster run, counts match the Mac |
| SOPS + age for secrets (instead of Sealed Secrets) | Done. Age key backed up, second place still to do |
| Tutor personas via ConfigMap and Job, applied by Flux | Done |
| Close sign-up on Open WebUI | Now |
| Monorepo layout | Started: cloudflared and fsi-scraper are in `apps/` |
| Brasil dashboards in the KubeCraft Grafana (no second stack) | Next |
| Harden every app | Next |
| Flux image automation | Next |
| Traefik hostnames for every tile | Partly |
| Dev workflow for fsi-scraper and coach: mise, pre-commit, uv, Trivy, GitHub Actions, GHCR, k3d tests | Partly |
| PR review: a GitHub Actions workflow sends each PR to Ollama and posts the review | Later (replaces the Claude Code and n8n review ideas) |
| Ansible provisioning | Later |
| Terraform + AKS | Later |
| CloudNativePG backups and tested restore | Later |
| Decide the backup target: 2 TB drive on `dell-node`, object storage, or both | Later |
| Shared storage | Later |
| Tailscale | Later |
| Loki, Uptime Kuma | Later |
| MinIO, FFmpeg, Whisper | Later |
| Omni, Talos, Cilium, External DNS | Second cluster on `biggie-smalls` |
| Forgejo | Later |
| Authentik SSO, search | v2 |
