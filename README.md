### Hi, I'm Lili DL 👋
*Cognitive Psychologist · Psychotrauma Specialist (EMDR) · Specialization in Artificial Intelligence @UBA*

[![X](https://img.shields.io/badge/X-%40IAcriolla-000000?style=flat&logo=x&logoColor=white)](https://twitter.com/IAcriolla)
[![GitHub](https://img.shields.io/badge/GitHub-IAcriolla-181717?style=flat&logo=github)](https://github.com/IAcriolla)
[![KuriOS Demo](https://img.shields.io/badge/KuriOS-Live_Demo-5B3FD6?style=flat)](https://kurios-three.vercel.app/)
[![KuriOS Docs](https://img.shields.io/badge/KuriOS-Docs_%26_ADRs-7B5CF0?style=flat)](https://kurios-docs.mintlify.site/)

## About Me 📌 

> I love human chaos, artificial intelligence and complex problems.

- Cognitive psychologist with an **AI Specialization @ UBA**
- Psychotrauma specialist (EMDR)
- Active in OSS, Local-first AI & Hermes community
- Building from Argentina

## Featured Project: KuriOS 👀

> **The Operating System for Curiosity.** *Stop hoarding readings. Start finishing them.*

**KuriOS** is an open-source (`Apache-2.0`), local-first, bilingual (`ES/EN`) personal learning library built for curious minds and ADHD-friendly workflows. Drop in PDFs, EPUBs, Markdown, or web links and turn them into chapter-synced audiobooks with W3C highlights, Push-to-Talk voice notes, offline phone listening (`KuriOS Lite`), and a cited Q&A companion that abstains when your sources have no answer.

- **Try it in your browser (zero setup):** [kurios-three.vercel.app](https://kurios-three.vercel.app/)
- **Documentation, Quickstart & ADRs:** [kurios-docs.mintlify.site](https://kurios-docs.mintlify.site/)
- **Source code:** [lilidl-nft/kuriOS](https://github.com/lilidl-nft/kuriOS)

**Under the hood:**
- `PostgreSQL 17` + `pgvector` (hybrid lexical + vector RRF search), SHA-256 content-addressed storage, and a persistent `SKIP LOCKED` job queue.
- Segmented bilingual TTS (`sherpa-onnx` + `.m4b` export) and local `Faster-Whisper` Push-to-Talk STT.
- `W3C Web Annotation` anchors that survive zoom, reflow, and new editions, plus deterministic citation verification.
- Tested end-to-end with `Playwright` (Chromium & WebKit), `Hypothesis` property-based tests, and `WCAG 2.2 AA` audits.
---
## Featured Project: MutantQA 🧬

> **Code coverage tells you which lines ran. Mutation testing tells you whether your assertions would notice if those lines were wrong.**

**MutantQA** is an open-source (Apache-2.0) toolkit of seven agent skills for search-based mutation testing. It breeds one-token defects into your Python code, runs your suite against each mutant in isolation, and when a mutant survives, it hunts for the input that kills it with **simulated annealing** or a **genetic algorithm**. Every killing input becomes a regression test you can keep. Works with Codex, Claude Code, Antigravity and Oh My Pi (omp), with reproducible evidence and GO / NO-GO / BLOCKED verdicts.

In the bundled demo, two hand-written tests kill 8 of 13 mutants. With the same budget, random sampling kills none of the 5 survivors and annealing kills all 5, rediscovering the exact boundaries on its own.

- Quick start for Windows, WSL, macOS and Linux: [Getting started](https://github.com/lilidl-nft/MutantQA#quick-start)
- Agent walkthroughs, reproducible end to end: [Agent workflows](https://github.com/lilidl-nft/MutantQA/blob/main/docs/agent-workflows.md)
- Source code: [lilidl-nft/MutantQA](https://github.com/lilidl-nft/MutantQA)

**Under the hood:**
- `create-mutants`: AST-based mutant generation (relational, arithmetic, constant and negated-condition operators) and a mutant schema that switches any mutant on at run time.
- `kill-mutants`: per-mutant isolated runs with timeouts, then annealing or genetic search guided by a reach, infect and propagate fitness function. Reports diagnoses, proven equivalent mutants and **possible dead code**, such as a clamp that can never clamp or a condition that can never be true.
- `shrink-suite`: genetic test-suite minimization that keeps every killed mutant killed.
- `break-invariants`: property-based testing with annealing toward documented boundaries and counterexample shrinking.
- `inject-faults`: controlled failure simulation, recovery validation, idempotency checks and state integrity.
- `measure-cost`: median and p95 latency, CPU time, peak memory and retained allocations.
- `gate-release`: eight sequential review stages with SHA-256 evidence integrity, resumable execution and JSON and Markdown reports.
- Pure Python 3.11+ standard library, tested in GitHub Actions on Windows, macOS and Linux.

---
## 📬 Connect with me

*   **X (Twitter)**: [@IAcriolla](https://twitter.com/IAcriolla)
- **GitHub:** [@lilidl-nft](https://github.com/lilidl-nft)

<!---
lilidl-nft/lilidl-nft is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
