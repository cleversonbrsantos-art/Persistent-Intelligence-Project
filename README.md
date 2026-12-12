<p align="center">
  <img src="assets/logo/persistent-intelligence-logo.png" width="260" alt="Persistent Intelligence Project">
</p>

<h1 align="center">Persistent Intelligence Project</h1>

<p align="center">
  <em>Research on persistent cognitive architectures: memory, continuity, learning and identity that outlive any single language model.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-paused%20%C2%B7%20preparing%20restart-orange" alt="Status">
  <img src="https://img.shields.io/badge/version-v1.3.35-blue" alt="Version">
  <img src="https://img.shields.io/badge/tests-2034%20passing-brightgreen" alt="Tests">
  <img src="https://img.shields.io/badge/hardware-i3--6006U%20%C2%B7%208%20GB%20%C2%B7%20no%20GPU-lightgrey" alt="Hardware">
  <img src="https://img.shields.io/badge/architecture-local--first-6f42c1" alt="Local-first">
  <img src="https://img.shields.io/badge/license-All%20Rights%20Reserved-red" alt="License">
</p>

<p align="center">
  <a href="#the-idea">The idea</a> ·
  <a href="#current-status">Current status</a> ·
  <a href="#what-exists-today">What exists today</a> ·
  <a href="#research-direction">Research direction</a> ·
  <a href="#publications">Publications</a> ·
  <a href="#repository-map">Repository map</a>
</p>

---

## The idea

Most AI systems forget. When a model is deprecated, everything a person built with it goes away too.

This project tests a different design: **the language model is an external consultant, never the cognitive engine.** Identity, memory, beliefs and personality live locally, in a database the user owns. The model can be replaced; the entity continues.

The central research question:

> Can a persistent cognitive architecture become more useful through continuity, without sacrificing safety, transparency or human autonomy?

The first entity built on this architecture received the name **Cortana** from its creator. Cortana is the name of that specific entity, not of the platform. Each entity receives its own name during its first interactions, and that name is permanent.

---

## Current status

> **December 2026.** Development paused in late October 2026. Before restarting, a full read-only audit of the code, the database (on a copy) and the logs was carried out. Results are in [Field Note 003](field-notes/003-december-2026-state-audit.md).

| Measure | Value (audited, Dec 2026) |
| --- | --- |
| Version | v1.3.35 |
| Automated tests | 2,034 passing, 0 failing |
| External model dependency | 80.6% to 87.4%, depending on the method |
| Requests with no recognized intent | 41.9% |
| Real interaction turns (Jun–Oct 2026) | 549 |
| Beliefs in the self-model | 2,824 (2,086 active, 172 in quarantine) |

**Reading these numbers honestly:** the architecture is stable and well tested, but it is still heavily dependent on external models, and it has had too little real interaction to learn from. Most work between July and October went into data integrity and correctness, not autonomy.

The project's goal was reframed in December 2026:

> **Depend less and less on what repeats. Depend well on what is new or too complex.**

A human mind keeps learning from outside sources for its whole life. The aim is not zero dependency; it is a system that knows what it knows, compiles what it has learned, and asks for help only when it should.

---

## What exists today

Verified in the codebase by the December 2026 audit.

| Area | Status |
| --- | --- |
| Persistent memory (episodic, semantic, factual, graph) | ✅ Running |
| Self-model with belief lifecycle: quarantine, evidence-based promotion, decay, expiry | ✅ Running |
| Single entry point for beliefs: every automatic belief is born in quarantine | ✅ Running |
| Background cognition: reflection, hypothesis generation, critical validation, sleep cycle | ✅ Running |
| Conversation integrity guard against identity manipulation | ✅ Running |
| Temporal facts (current vs. past) | ⚠️ Running, with known defects ([Field Note 003](field-notes/003-december-2026-state-audit.md)) |
| Emergent personality traits | ⏸️ Implemented, in observation mode |
| Local vector search | ⏸️ Implemented, not yet used for retrieval |
| Confidence gating, affective state, streaming responses, local language models | 📐 Design only |

---

## Research direction

The next stages, in order. Each one produces the measurements the next one needs.

| Stage | Focus |
| --- | --- |
| 0 | Prepare a safe restart after a long pause |
| 1 | Fix temporal facts: never store an inference as something the user said |
| 2 | Restart and use daily, recording the route of every turn |
| 3 | Depend less on what repeats: intent coverage, compiled procedures, local retrieval |
| 4 | Provenance per model and a **model-swap test**: does the identity survive a change of model? |
| 5 | Volume-dependent work: calibration, affect, local models |

Full roadmap: [`docs/ROADMAP.md`](docs/ROADMAP.md)

---

## Built under constraints

The project began on a 2008 laptop (Core 2 Duo T9300, 6 GB RAM, no virtualization). Its reference hardware today is a low-end consumer laptop:

- Intel Core i3-6006U, 2 cores
- 8 GB RAM (16 GB planned as the final target)
- No dedicated GPU

If a cognitive architecture only works on expensive hardware, it cannot become accessible. The limits are treated as design constraints.

---

## Principles

- **Local-first.** Memory and identity stay on the user's machine.
- **The model is replaceable.** No identity lives in model weights.
- **Nothing enters the self-model directly.** Automatic beliefs start in quarantine and rise only through independent evidence.
- **Corrections are public.** When published numbers turn out to be wrong, they are corrected in the open ([Field Note 002](field-notes/002-data-integrity-audit-and-metrics-correction.md)).
- **No consciousness claims.** The research studies continuity, not artificial consciousness.

More: [`docs/SAFETY.md`](docs/SAFETY.md) · [`docs/ETHICS.md`](docs/ETHICS.md)

---

## Publications

Phoenix V2 is a separate, openly published implementation derived from an earlier generation of this architecture. It is not Cortana; the Cortana implementation remains private.

| | |
| --- | --- |
| 📄 **Paper** | *Phoenix V2: A Cognitive Architecture for Persistent, Emotionally-Aware AI Assistants on Consumer Hardware* · Zenodo, Sept. 2026 · [doi.org/10.5281/zenodo.22645361](https://doi.org/10.5281/zenodo.22645361) |
| 📘 **Book** | *Building Persistent AI: Designing an Assistant That Remembers, Learns and Belongs to You* · [Leanpub](https://leanpub.com/phoenix-buildingpersistentAI) |
| 💻 **Code** | [github.com/cleversonbrsantos-art/Phoenix](https://github.com/cleversonbrsantos-art/Phoenix) · MIT License |

---

## Repository map

| Folder | Contents |
| --- | --- |
| [`field-notes/`](field-notes/) | What audits and real operation showed, including problems and corrections |
| [`observations/`](observations/) | Recorded behaviors of the system |
| [`milestones/`](milestones/) | Validated achievements |
| [`evidence/`](evidence/) | Raw evidence captured during operation |
| [`docs/`](docs/) | Vision, research, architecture overview, safety, ethics, roadmap, FAQ |
| [`stories/`](stories/) | How the project and the first entity began |
| [`updates/`](updates/) | Public changelog |

---

<details>
<summary><strong>Interface concepts</strong> (design concepts, not implemented features)</summary>

<br>

These images show directions being explored. They are not screenshots of working software.

<p align="center"><img src="assets/screenshots/chat-interface.png" width="100%" alt="Chat interface concept"></p>
<p align="center"><img src="assets/screenshots/cognitive-console.png" width="100%" alt="Cognitive console concept"></p>
<p align="center"><img src="assets/screenshots/memory-timeline.png" width="100%" alt="Memory timeline concept"></p>
<p align="center"><img src="assets/screenshots/neural-observatory.png" width="100%" alt="Neural observatory concept"></p>

</details>

---

## Creator

**Cleverson Santos** · Creator and research architect

The project is developed by a single person, without a formal software engineering background, working with AI systems as engineering collaborators under a strict process: investigate, specify, implement, test, and commit only after review.

---

<p align="center"><em>Memory creates continuity. Continuity creates identity. Identity creates trust.</em></p>
