# Field Note 003 — December 2026 State Audit: What Runs, What Is Designed, and What the Data Shows

## Context

Development paused in late October 2026. The project was not continued with a different, unvalidated model; it was put on standby instead.

Before restarting, a full read-only audit was carried out on 11 December 2026:

* the whole codebase and its documentation;
* the database, queried only on a verified copy;
* the logs;
* every open item in the internal backlog.

No external model was called during the audit, and nothing was changed. The production data had the same hash before and after.

---

# 1. State of the codebase

| Item | Value |
| ---- | ----- |
| Version | v1.3.35 |
| Automated tests | 2,034 passing, 0 failing |
| Versions since mid-July 2026 | 71 |
| Size | about 31,000 lines in 100 modules |

Most of those 71 versions were integrity and correctness work: test isolation, a single quarantined entry point for beliefs, evidence-based promotion, and fixes to belief consolidation.

---

# 2. External model dependency, re-measured

| Method | Result |
| ------ | -----: |
| Same formula as the June 2026 audit, on real sessions only | 87.4% |
| Runtime metric recorded by the system, after test isolation | 80.6% |
| June 2026 audit (Field Note 002) | 86.5% |

Dependency has barely moved since July. The work of that period improved the reliability of memory, not autonomy.

---

# 3. What real requests look like

Share of real interaction turns by intent:

| Intent | Share |
| ------ | ----: |
| Unclassified | 41.9% |
| Factual questions | 24.4% |
| Questions about the entity itself | 9.3% |
| Technical requests | 7.3% |
| Greetings | 5.5% |

Field Note 002 reported shares of external calls. This table reports shares of all turns, so the two are not directly comparable. The unclassified group is still the largest single cause of external calls.

---

# 4. How much of the conversation repeats

Measured over 549 real turns:

| Measure | Result |
| ------- | -----: |
| Identical to an earlier message, after normalization | 5.8% |
| Near-identical (local embedding, cosine ≥ 0.95) | 17.1% |

This measures repeated sentences, not repeated kinds of request. The sample is small. The next measurement will group by intent, after a period of regular use.

---

# 5. Real usage volume

The database holds 549 real user turns across three long sessions, from June to October 2026. The monthly count fell sharply after July (15 turns in August, 27 in September, 8 in October).

Most activity in that period was development, not conversation. A system that learns through interaction had very little interaction to learn from.

---

# 6. Designed versus implemented

Several components discussed in planning documents exist only as design:

* confidence gating with per-domain calibration;
* an affective state;
* streaming responses;
* local language models;
* most of a larger module roadmap.

Some components are built but not used yet: local vector search (vectors are written, never queried), graph analysis, and writing to procedural memory.

---

# 7. Problems found

Stated plainly, without fixes applied yet:

* A fact inferred by a model can be stored as if the user had stated it, with nothing to tell the two apart.
* A fact marked as ended cannot be reopened, and new information can overwrite it.
* Some common ways of saying that something has ended are not detected.
* Time-based quarantines count the time the system was switched off.
* No record shows which model generated each belief, hypothesis or reflection.

---

# 8. Consequences

The project's goal was reframed:

> **Depend less and less on what repeats. Depend well on what is new or too complex.**

The next stages:

1. Prepare a safe restart.
2. Fix temporal facts.
3. Restart and use the system daily, recording the route of every turn.
4. Reduce dependency on repeated requests.
5. Record model provenance and run a model-swap test: does the identity survive a change of model?
6. Only then, the work that depends on volume.

---

# Why this is being documented

Field Note 002 corrected numbers that made the system look better than it was. This note does the same for plans that could be mistaken for working features.

A research record is only useful if it separates what runs from what is intended.
