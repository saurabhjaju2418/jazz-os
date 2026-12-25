# Jazz OS

> A personal AI agent operating system dashboard by **Saurabh Jaju** — full Apple-style liquid glass UI over a classical painting.

## In simple words

**Why does this project exist?**
Saurabh runs many projects and AI agents at the same time — Beacon, VaultFind, Project 3, Project 4, Jazz UI Kit, Jazz Love Mosaic, daily content, and more. Jazz OS is one screen where he can see everything: which agents are working, what tasks are open, which projects are live, and how much AI usage is happening.

**Who uses it?**
Saurabh himself, every day. A non-technical visitor can also open it and understand, in plain English, what each agent and project does.

**How do you use it? Step by step**
1. Open Jazz OS. You see a glass dashboard over a classical painting.
2. Look at the left sidebar: Agents, Tasks, Projects, Usage, Terminal.
3. Click **Agents** — a Conductor (the boss agent) gives work to specialist agents: Engineering, Content, Finance, Marketing, Research.
4. Click **Tasks** — see what is open, running, and done.
5. Click **Projects** — open Beacon, VaultFind, Project 3, Project 4, Jazz UI Kit, or Jazz Love Mosaic in one tap.
6. Click **Usage** — see AI cost and token usage in simple charts.
7. Pick your language (mother-tongue picker, English by default) and theme: Dark, System, or Day. Pick a gem colour to tint the glass.

**Example**
Morning: Saurabh opens Jazz OS, sees the Content agent has today's reel draft ready, the Engineering agent finished loop testing, and one task needs his approval. He approves it from the Tasks board. Done in one minute.

**What happens in the background, in simple words**
The dashboard is a web app. Agent and task data is stored in a small database. Numbers marked "sample" or "simulated" are demo data, honestly labelled — they are not claimed as live.

## Tech stack
- React + TypeScript frontend, full liquid glass UI, gems selector
- i18n mother-tongue picker (English default), Dark / System / Day themes
- Docker + Kubernetes ready, CI/CD ready — see `docs/DEPLOYMENT-CI-CD-DOCKER-K8S.md`
- API versioning rule for any backend API: canonical `/api/v1/...`, old `/api/...` kept as a compatible alias

## Status
Building. The glass UI lives in the Jazz OS space first; code syncs to this repo when the space build is ready. Honest labels only — nothing here is claimed live until verified.

## License
MIT
