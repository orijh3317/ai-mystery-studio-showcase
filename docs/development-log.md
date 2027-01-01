# Development log

[Home](../README.md) · [Roadmap](development-roadmap.md) · [Model evaluation](model-evaluation.md)

## Milestone index (through December 31, 2026)

Entries through December 30 consolidate existing public records; later entries summarize newly reported milestones. They do not assert unreported runs or count tests cumulatively. Each result is scoped to its reported candidate, suite and reviewer.

| Date | Milestone | Recorded evidence / scope |
| --- | --- | --- |
| Dec 4 | Deterministic transition engine | 173/173 Studio and 48/48 legacy developer tests; separate review, no independent rerun |
| Dec 5–6 | Memory diagnostics and pilot | Recall acceptance failed; separate 20-call diagnostic; 18-call comparison and 75/75 independent preparation QA |
| Dec 7 | Cognition, projection, persistence, observer design | 37/37 projection and 210/210 candidate mock QA; 9/9 real-database prototype tests with conditional QA; document-level design passes |
| Dec 8–10 | Autonomous cognition, shared engine, HTTP, case portability | Mock prototypes 359/359 and 432/432 on distinct snapshots; merged 371/371 + 48/48 baseline and independent actual local HTTP; separate case integration 377 passes and 10 setup errors |
| Dec 16–19 | Live-model prototype and offline research consolidation | Historical 36-turn live-model sessions; technical preflight and evaluation adapter had separate mock scopes; not validation of merged product |
| Dec 23 | Browser gameplay consolidation | 507 game and 509 Studio developer checks; automated review had open findings |
| Dec 24 | Relationship-aware reactions | 528 checks + 126 subordinate checks; 25 scenes; separate runner 508 pass / 1 failure; no independent runtime QA |
| Dec 26–27 | Iterative play, evidence UI, Observer | 558 checks + 146 subordinate checks and three iterative 36-turn playthroughs (not blind); later 886 checks + 199 subordinate checks, 37 scenes before journal integration |
| Dec 30 | Evidence-guided investigation, hybrid NPC decisions and recovery | 1,752 checks + 256 subordinate checks; 40 Chrome scenes on rerun; bounded proof-path and simulated fault-recovery checks already included; automated review findings unresolved, no paid model or device retest |
| Dec 31 | Expanded 48-turn gameplay and inference-budget adjustment | 1,781 Python tests on the initial integration candidate; 1,782 on a later candidate; three reported GPT-backed completions; two reported completed sessions used 375 and 387 model calls; browser timing reruns and review limitations |

## December 31 — expanded gameplay and live workload evidence

The browser baseline integrated 48 turns (15-minute game-time increments), an ending collection, revised inquiry timing, evidence interactions and presentation. The integration report states that canonical case data, schema, proof conditions and the shared engine were preserved. The initial candidate was tested in a fresh checkout: 1,781 Python tests passed, with one existing dependency warning. Of 51 browser scene checks, 48 passed in parallel; the three timing-sensitive checks passed on individual reruns. Evidence custody, submission, ending UI and simulated browser play passed. Three GPT-backed development playthroughs reached endings; one new interaction rule was exercised only with mock responses. Exact live-play build, model configuration and blind-play protocol are not established by the report.

Follow-up development reports record two completed 48-turn sessions with 375 and 387 model calls, respectively. These may overlap the three reported completions and are not additional sessions for counting purposes. The default per-session inference allowance was raised in response; this is a budget change, not evidence of improved model efficiency. On the later candidate 1,782 Python tests passed after one obsolete expectation was corrected; 50 of 51 browser scenes passed in the parallel run and the remaining scene passed on individual reruns. Other browser interaction and simulated play checks passed on the preceding candidate, before the test-only correction. No totals are cumulative. A related follow-up verified record lifecycle handling with synthetic fixtures only; no real saved-play records were used for that check.

Automated review of the main integration did not complete; a later automated review reported unresolved findings, and a second review service did not complete the follow-up reviews. These are developer-reported engineering checks, not independent runtime QA, a security assessment or production readiness. Audio, physical-device and Safari verification were not established. Controlled fixed-build live inference, review follow-up and independent runtime QA remain next steps. See [model evaluation](model-evaluation.md#expanded-48-turn-workload-december-31-2026).

The December 31 documentation reorganization preserves the prior public documents as exact Git blob snapshots, not redacted summaries. See the archive for detailed test conditions, failures, model measurements, scope and follow-up items not repeated here.

## Historical records — preserved original versions

- [English showcase / detailed milestone records](archive/2026-12-30/README.md)
- [Korean showcase](archive/2026-12-30/README.ko.md)
- [Research, QA, and previous roadmap](archive/2026-12-30/docs/development-roadmap.md)
- [Architecture](archive/2026-12-30/docs/architecture.md)
- [NPC memory research](archive/2026-12-30/docs/npc-memory.md)

Original public baseline: [b25f5c8](https://github.com/orijh3317/ai-mystery-studio-showcase/commit/b25f5c814701ea310741b3d66a25f08ffa88719c).

Future updates should add one entry per meaningful verified milestone, linking detailed research or validation notes. Keep earlier records intact; label corrections and new evidence clearly.
