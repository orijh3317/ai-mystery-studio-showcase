# AI Mystery Studio

**A mystery game where every NPC has a mind of their own.**

[한국어](README.ko.md) | [Architecture](docs/architecture.md) | [NPC memory](docs/npc-memory.md) | [Roadmap](docs/development-roadmap.md)

AI Mystery Studio is an independent game development project exploring free-form conversations, character-specific memory and emergent mystery narratives. Players investigate through natural language rather than predefined dialogue choices.

## What we are building

- NPCs with individual personalities, knowledge, beliefs, emotions and goals.
- Independent memories that distinguish observation, hearsay and inference.
- A game engine that validates proposed actions and protects established facts.
- Dynamic events and multiple outcomes shaped by player and NPC decisions.
- Reusable, data-driven case packages.

## Development status

Under active development. The deterministic case execution engine, recipient-scoped state projection and local HTTP API have been integrated and independently reviewed. Regression fixtures exist. Independent review of the reception and audience-permission design has passed at the document level. An isolated database prototype and a standalone memory-projection mock have undergone independent QA. Product integration, reliable long-term recall and autonomous behavior remain open. This is not a released game.

## Research highlights — December 2026

| Evidence | Result |
| --- | --- |
| Local LLM memory pilot | 18/18 calls completed; no retries or paid API calls |
| Recall plus source attribution | History 2/4; structured JSON 3/4; natural-language projection 1/4 |
| Independent blinded scoring | 96/96 scoring cells agreed; not an accuracy metric |
| Standalone projection mock | 37/37 direct tests; 210/210 candidate regression tests |
| Original engine regression | 48/48 tests passed |
| PostgreSQL prototype | 9/9 real-database tests; conditional independent QA |

The memory pilot is small and diagnostic, not proof of representation superiority. Mock tests are not live-model validation. Database QA is scoped to an isolated prototype. See [research results and limitations](docs/development-roadmap.md), [cognition research](docs/npc-memory.md) and [architecture](docs/architecture.md).

## Integrated engine validation — 2026-12-09

The merged engineering baseline passed 371/371 Studio offline regression tests and 48/48 legacy engine tests, as well as a case conversion check. Independent testing over actual local HTTP verified eight ending paths and two additional alternative paths, recipient and session isolation, and API error contracts. These are deterministic engineering results, not live-model or release validation.

No live LLM calls were performed for this milestone. Client integration, long-horizon memory and autonomous NPC behavior remain open.

## Live-model browser prototype — 2026-12-19

A separate experimental browser runtime recorded three completed 36-turn sessions on December 17–18 using Gemini. These are documented local development measurements, not independently reproduced benchmarks or validation of the merged Studio engine.

| Session | Model calls | Estimated inference cost | Recorded actions | Mean / p95 action wait |
| --- | ---: | ---: | ---: | ---: |
| A | 268 | $0.2477 | 72 | 1.25 s / 3.17 s |
| B | 250 | $0.2404 | 70 | 1.32 s / 4.44 s |
| C | 245 | $0.2234 | 69 | 1.19 s / 3.03 s |

Costs are token-price estimates, not invoices. Action waits include actions that consume no game turns; they are not model-only latency measurements. Three sessions do not establish general reliability or narrative quality.

A separate scripted-player live-model run on December 16 completed 36 turns, with 250 recorded model calls, an estimated inference cost of $0.2350, and mean / p95 / maximum player-turn waits of 1.9 / 4.0 / 8.4 seconds. Cumulative model-call time was 5.2 minutes, not total session wall-clock time. This developer-reported measurement predates repository integration and uses a different code snapshot and timing protocol from the browser sessions above; it is not directly comparable and has not been independently reproduced. Historical call counts do not establish the number of HTTP attempts including retries. No new inference, regression or gameplay-quality validation is claimed for the subsequent reliability candidate.

A December 17 development snapshot reported 77 gameplay and 28 story tests passing. A separate December 19 mock-model validation reported 68 targeted tests and 28 selected regression tests passing, with one pre-existing selected-test failure excluded from those counts. Browser emulation was checked, but real-device validation and live-model validation of the latest changes remain open. These test counts refer to different snapshots and are not additive.

At the December 19 checkpoint, the browser prototype was a separate experimental path and repository integration was pending. The subsequent consolidation is described below.

## Browser gameplay consolidation — 2026-12-23

The experimental browser runtime was merged into the development repository, bringing together a shared game-rule layer, interchangeable model backends, cinematic presentation and loading of the canonical case package. Repository integration is distinct from deployment or validation of a production-ready game.

The integration report records 507 passing mock-game checks and 509 passing Studio regression checks, as well as targeted Chrome checks for presentation and evidence interactions. These are developer-reported results; the counts are not additive and were not independently rerun for this showcase. Automated code review completed with findings still open, so this is not an independent QA pass. No live inference or deployment was performed for this integration milestone.

Next steps are review follow-up, independent regression and live-play evaluation, and progressive web app and real-device validation. No claim of model quality, production reliability or release readiness is made.

## Relationship-aware NPC reactions and browser regression — 2026-12-24

The default browser runtime now integrates relationship-sensitive character reactions, observation-aware NPC decisions, updated mobile cinematic staging and consistent evidence custody. The integration report confirms that the canonical case data, earlier case revision and original schema fingerprints were preserved. This is a merged implementation milestone, not a release.

| Developer-reported validation | Result |
| --- | --- |
| Browser-game Python suite | 528 checks passed, with 126 subordinate checks also passing |
| Browser presentation and evidence custody | 25 scene checks and a separate custody check passed; all 10 execution batches completed |
| Studio direct regression | 509 passed |
| Separate offline regression runner | 508 passed, 1 failed; the report attributes the interruption-recovery failure to a subprocess execution restriction |

These counts describe different suites and execution modes and must not be added together. The separate runner was not a clean pass. Two development playthroughs compared different NPC observation histories, and a recorded session was replayed at a mobile-sized browser viewport to check presentation. This does not establish general model quality or physical-device compatibility.

An automated code review of the integrated candidate completed with no reported findings; a second automated review did not complete after the change was merged. The reviewed candidate and merged repository have the same tree. This is not an independent runtime QA pass or a dedicated security review. Next steps include reproducing the regression under unrestricted test conditions, independent gameplay and model-quality evaluation, real-device Safari testing and verification of commercial-use rights for media assets. Production deployment and release readiness are not established.

## Browser interaction and NPC observability — 2026-12-27

Two successive changes were merged into the browser gameplay development baseline. The first refined cinematic transitions, evidence transfer and submission, and character reactions while preserving the canonical case data.

| Developer-reported validation of the interaction candidate | Result |
| --- | --- |
| Python gameplay checks | 886 passed, with 199 subordinate checks also passing |
| Browser presentation | 37 scene checks passed |
| Evidence handling and submission UI | Passed, including submission at three viewport sizes |

The counts refer to the interaction candidate before the observation-journal integration and are not additive. They have not been independently reproduced for this showcase. A development playthrough reached an ending while the code was being refined; it was not a frozen-build blind playtest. Real-device and paid-model retesting were not performed for this milestone.

A separate December 26 intermediate development snapshot records 558 passing Python checks (with 146 subordinate checks), 27 passing browser scene checks and a passing evidence-custody check. Three newly started development playthroughs followed different player interaction strategies and reached submission and an ending after 36 turns each. Two used a desktop-sized viewport and one used a mobile-sized viewport. The broader development checks also covered three simulated mobile viewport sizes, a desktop viewport and the WebKit browser engine. These were iterative developer checks: code changed during play, and the first submission used a reference answer. They were neither frozen-build nor blind playtests, and WebKit emulation does not establish physical-device Safari compatibility. The historical counts are not additive with the December 27 results. No independent QA or cross-model dialogue-quality validation is claimed for these sessions.

The second change introduced a local, model-independent NPC observation journal for new browser and command-line sessions. It records character state, newly acquired memory and event provenance for developer analysis, separately from player-facing records. It distinguishes engine-managed state from emotional expressions in dialogue and does not feed its observations back into model context or game decisions. The development report records targeted regression checks for browser initialization and separation from player-facing logs. Recording is best-effort: a write failure should not interrupt gameplay, and missed observations may not be recoverable. Private journal contents are not published.

Automated code review completed with no reported findings for both reviewed candidates; a second review service did not complete after the changes were merged. This is not independent runtime QA or a dedicated security review. No fresh full-suite result is claimed for the combined baseline. Next steps are independent regression on that baseline, controlled live-model evaluation and real-device testing. Neither the observation journal nor the presentation checks establish emergent behavior, long-term recall accuracy or release readiness.

## Evidence-guided investigation and hybrid NPC decisions — 2026-12-30

A new browser-game candidate was merged into the development baseline. It extends evidence collection and proof-submission guidance, and introduces hybrid NPC crisis decisions based on character relationships and current game state. The engine remains responsible for validating outcomes. An earlier media-only change refreshed 33 assets and passed two targeted playback and character-media request checks.

| Developer-reported validation of the gameplay candidate | Result |
| --- | --- |
| Python test suite | 1,752 passed, with 256 subordinate checks also passing |
| Chrome presentation suite | 40 scene checks passed on rerun |
| Evidence custody and submission | Passed, including three submission viewport sizes |
| Simulated browser play | Passed at desktop and mobile viewport widths |

The initial Python run encountered a local server permission restriction and was rerun using an isolated test server. One scene check missed dialogue presentation in an initial parallel run; both its individual rerun and the full 40-scene rerun passed on the same candidate. A framework deprecation warning remained. The development report records preservation of the canonical case data and existing proof conditions. Counts describe separate checks and must not be added together.

The same candidate also includes a deterministic proof-path regression simulation. It evaluates alternative investigation starting conditions and combinations of evidence availability, with assertions requiring at least one complete-proof route in each modeled starting category. Separate regression cases cover recovery of concealed evidence with and without direct observation. These checks are included in the reported Python suite above, not additional test totals. This is bounded, developer-reported offline verification: it does not establish that every simulated state is solvable, that every real player can discover a valid route, or that live NPC behavior preserves solvability.

The same December 30 regression suite also added synthetic fault-recovery checks for the browser runtime. A simulated model timeout tests restoration of the uncommitted turn while preserving inference-attempt accounting, followed by session restoration and successful progress on a fresh request. Separate tests exercise handling of invalid or incompatible saved-state fixtures and verify that unperformed actions do not produce committed world-state effects. These checks are part of the existing reported Python total, not additional results. They are bounded mock-based developer tests, not evidence of live-provider recovery, production durability or a completed security assessment. Independent fault-injection and live-provider recovery evaluation remain next steps.

These are developer-reported results, not independently reproduced measurements. Automated code review completed with unresolved findings; the milestone is not an independent QA pass, a security clearance or a release. Physical-device and paid-model retesting were not performed, and no production deployment is claimed. Next steps are review remediation, independent regression and controlled live-model and real-device evaluation.

## Live NPC recall failure analysis — 2026-12-05

Earlier local-model acceptance testing distinguished successful transport from correct character memory. The initial run stopped at call 6 of a 50-call ceiling after a same-session recall failure. A separate 24-call diagnostic completed; exact recall changed from 0/6 to 5/6 between two question formulations, below the predefined 6/6 criterion. Multiple wording changes prevent attributing the difference to one factor. A formal retest stopped at call 38 of a 72-call ceiling after a combined recall and source-attribution failure.

Within the 38-call formal retest, an independent reviewer separately scored three six-response conditions. The unmodified earlier question achieved both exact recall and explicit source attribution in 0/6 responses. In two modified-question conditions, exact recall was 3/6 and 6/6 respectively, but the combined criterion was only 1/6 in each. In the latter condition, five responses recalled the requested value without explicitly attributing its source. This illustrates why recall alone is insufficient as a memory acceptance metric; an omitted attribution is not evidence that the model internally misidentified the source. The conditions do not isolate a causal factor, and these historical results do not overturn the failed acceptance gate or establish session isolation.

A subsequent small diagnostic stopped after 1 of 20 planned calls due to memory pressure. An independent rerun with fresh synthetic samples and a separate execution directory then completed:

| Independent rerun metric | Result |
| --- | ---: |
| Valid local responses | 20/20 |
| Preparation calls | 4/4 |
| Exact recall | 4/16 |
| Correct explicit source attribution | 2/8 |
| Both recall and explicit attribution correct | 1/8 |
| Retries, remote calls and technical failures | 0 each |

The remaining 12 recall responses omitted the requested value; no incorrect value was reported in those 16 probes. Completion did not imply semantic success. These are historical, independently executed diagnostic results, not a new benchmark of the current engine. The original acceptance gate remains failed in the recorded evaluation, and formal isolation testing was not completed. The experiments have separate denominators and must not be pooled with the later 18-call representation pilot. Next steps are controlled wording comparisons, independent scoring and longer-horizon validation before expanding autonomous behavior.

## Local NPC model comparison — research records consolidated 2026-12-19

A separate local research series, with an initial comparison dated December 4, tested Korean dialogue, persona differentiation, memory, source attribution and action proposals on synthetic scenarios. The following anonymized measurements are documented in the development reports; they have not been independently reproduced for this showcase. This is distinct from the 18-call memory pilot above.

| Local candidate | Warm short-response median (20 samples) | Median time to first token (19 samples) | Three serial NPC calls (one example) |
| --- | ---: | ---: | ---: |
| A — 35B class | 1.347 s | 0.297 s | 6.293 s |
| B — 12B class | 1.921 s | 0.169 s | 5.902 s |
| C — 1.2B research control | 0.290 s | 0.025 s | 0.687 s |

All used an 8,192-token context on a local 48 GB unified-memory system. Runtime, quantization, templates and cache conditions differed; the figures are not a controlled model-speed ranking and exclude end-to-end game latency.

- In a separate three-item memory comparison, candidates A and B each recalled all three identifiers and their meanings in all three context representations. Source attribution still varied; the sample does not demonstrate a recall advantage for any representation.
- A later set of 16 synthetic psychological-dialogue responses per candidate ended at the output-length limit in 11/16 cases for A and 9/16 for B. A separate 24B-class candidate completed all 16 responses without that termination reason, but still exhibited reasoning and action-validation failures.
- The fast research control showed weak persona differentiation. Across the study, valid output syntax did not guarantee factually grounded or authorized actions. No model proposals were applied to the game world in this experiment.

These are scoped research observations, not an independent QA pass, a model-quality leaderboard or a release-model selection. Some baseline measurements were reused from an earlier local experiment; raw measurement logs were not included in the consolidated repository records. No new inference or full regression was run as part of the December 19 consolidation. Next steps are repeated controlled comparisons, blinded human evaluation, longer-horizon tests and separate engine-side validation of proposed actions.

## Autonomous NPC cognition — offline candidates (records consolidated 2026-12-19)

A December 8 standalone cognition prototype implemented per-character memory and subjective state, information propagation, autonomous multi-turn interaction and engine-validated action proposals. A deterministic mock adapter, not a language model, drove the synthetic scenarios.

- The standalone candidate passed 10/10 targeted tests and 359/359 Studio offline regression tests. The scenarios covered player-free interaction, a zero-event control, minimal player intervention, repeatability, variation and bounded execution.
- A December 9 follow-up integration candidate explored a shared authoritative game state for player and NPC actions. Its development report records 432/432 Studio and 48/48 legacy regression tests passing in a temporary integrated snapshot, with no exclusions or skips.
- These are developer-reported results for separate historical snapshots; the totals are not additive and have not been independently reproduced for this showcase. Neither milestone demonstrates live-model autonomy, narrative quality or release readiness.

The December 19 consolidation preserved these candidates in the development repository and checked Python syntax and change hygiene, but did not rerun the full test suite or perform inference. Next steps are independent regression on the consolidated baseline, followed by bounded live-model evaluation and product integration validation.

## Case-package portability and proof-path QA — 2026-12-06 to 2026-12-10

A second internal playable package was integrated into the shared deterministic engine and case catalog on December 10. It reused the existing schema and preserved the earlier case packages. This is evidence of data-driven case integration, not a claim of a finished game.

- A December 6 independent, document-level QA review resolved all nine findings from the preceding round and independently reproduced 32/32 subset checks for proof-path consistency. The draft passed document-correction QA only; domain assumptions, runtime behavior and player experience were still unverified at that checkpoint.
- The December 9 implementation report records 16/16 targeted automated playtests, covering ten ending paths, alternative proof combinations and compatibility checks, plus 15/15 HTTP API tests and 48/48 legacy engine tests.
- A subsequent integration-candidate run recorded 377 passing tests and 10 setup errors attributed in the report to the isolated checkout's test-fixture discovery. This was not a clean full-suite pass; a clean rerun on the merged baseline remains unverified.

These historical results come from different snapshots and are not additive. The implementation tests were developer-reported, not independently reproduced for this showcase. Live-model play, independent runtime QA and human playtesting were outside the scope of these results. Next steps are a clean full regression and independent evaluation of the case in the autonomous NPC runtime.

## Technology

Python, JSON Schema, local Ollama inference. PostgreSQL 17, SQLAlchemy Core, psycopg and Alembic are used in an isolated persistence prototype; product integration is pending.

This repository is a public project showcase, not the game source repository. Story spoilers, private implementation and internal test assets are intentionally excluded.
