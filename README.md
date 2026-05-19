# Zen Algorithms

> Open-source dev tools. Local-first. Honest defaults.

We build software that runs on your machine, respects your data, and never asks "is it OK if we send this to our servers?"

<p align="center">
  <a href="https://github.com/cosmicflow-space/mnemos">
    <img src="https://raw.githubusercontent.com/cosmicflow-space/mnemos/main/docs/screenshots/04-chat.png" alt="Mnemos — personal RAG with file citations" width="800"/>
  </a>
  <br/>
  <sub><em>Mnemos: ask a question across your own folder, get a grounded answer with citations</em></sub>
</p>

---

## Featured project

### [Mnemos](https://github.com/cosmicflow-space/mnemos) — personal RAG for your laptop

Drop a folder of documents, ask questions in plain English, get answers with file citations. Your files never leave your machine — only the retrieved chunks are sent to whichever LLM you choose, and the audit log shows exactly what was sent.

- Free local embeddings (BGE-small via ONNX) — zero API keys for ingest
- Pluggable chat providers: Anthropic Claude, OpenAI, Ollama (more in v0.2)
- Single SQLite file at `~/.mnemos/mnemos.db` — no separate vector database
- Bearer-token auth on LAN binding, loopback bypass on `127.0.0.1`
- Roughly 90 seconds from `git clone` to first answer
- Cross-OS install driven by a single markdown playbook (macOS, Linux, Windows)

[![Stars](https://img.shields.io/github/stars/cosmicflow-space/mnemos?style=social)](https://github.com/cosmicflow-space/mnemos)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/cosmicflow-space/mnemos/blob/main/LICENSE)
[![Node: 22+](https://img.shields.io/badge/Node-22%2B-339933.svg)](https://nodejs.org/)
[![Status: Pre-release](https://img.shields.io/badge/Status-v0.1--rc-orange.svg)](https://github.com/cosmicflow-space/mnemos/blob/main/CHANGELOG.md)

```bash
git clone https://github.com/cosmicflow-space/mnemos.git
cd mnemos && node setup.mjs
```

---

## What we believe

- **Local-first beats cloud-first** when the data is personal
- **One strong opinion** per pipeline stage beats infinite configurability
- **Audit logs are not optional** — you should always know what left your machine
- **Security defaults should be hard-locked** — never trade safety for convenience
- **The best tools have a roughly 90-second time-to-wow**

---

## Stack we like

TypeScript · Next.js 15 · SQLite + sqlite-vec · Node 22 · pnpm workspaces · Vitest · ONNX runtime · zod

---

## Connect

- Web: [zenalgo.ai](https://zenalgo.ai)
- LinkedIn: [in/sammuthu007](https://linkedin.com/in/sammuthu007)
- X: [@CosmicKeys](https://x.com/CosmicKeys)
- Personal: [sammuthu.com](https://sammuthu.com)

---

<sub>Zen Algorithms LLC · MIT-licensed open source · Pull requests welcome</sub>
