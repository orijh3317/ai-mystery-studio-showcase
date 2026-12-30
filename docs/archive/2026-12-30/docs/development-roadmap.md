# Development roadmap

| Milestone | Status |
| --- | --- |
| Data-driven deterministic case engine | Initial implementation and regression testing completed |
| Reception and audience permission contract | Design review passed |
| Persistent storage and replay | Isolated PostgreSQL prototype: conditional independent QA pass; product integration pending |
| NPC memory retrieval and source recall | Local pilot completed; standalone mock projection independently tested; live validation pending |
| Beliefs, emotions and relationships | Draft cognition design revised through QA |
| Autonomous NPC interactions | Draft multi-turn scheduling design; implementation and latency validation pending |
| Browser gameplay and release validation | Planned |

No release date or model performance guarantee is claimed. The project prioritizes local development, controlled costs and incremental validation.

## Research update — 2026-12-06

### Memory representation and source attribution

A completed local pilot compared three ways of presenting character memory to a quantized 35B-class mixture-of-experts model through Ollama. Four paired scenarios were evaluated across two personas, with six preparation calls and twelve comparison calls. The comparison used a shared conversation prefix within each scenario and two independent blinded reviewers.

| Memory representation | Exact recall | Exact source attribution | Both correct |
| --- | ---: | ---: | ---: |
| A: Conversation history only | 2/4 | 3/4 | 2/4 |
| B: Explicit structured JSON slots | 3/4 | 3/4 | 3/4 |
| C: Natural-language memory projection | 2/4 | 1/4 | 1/4 |

The reviewers agreed on all 96 scoring cells (12 responses × 8 criteria). Agreement is not model accuracy. Natural conflicting-testimony probes achieved exact recall in 6/6 responses and correct recall plus attribution in 5/6. Synthetic identifier probes exposed recall failures and over-refusal, motivating separate evaluation of natural dialogue and defensive behavior.

### Local inference engineering

- All 18 planned model calls completed with no retries and no external or paid API calls.
- Total experiment wall-clock time was 3 minutes 54 seconds, including review and orchestration; this is not a per-response inference benchmark.
- With a verified single inference slot and an 8,192-token context, minimum observed available memory was 12.48 GiB, with no increase in swap during the run.

### Independent evaluation-harness QA

The December 6 preparation report records two independent reviewers reproducing 75/75 offline harness tests, with no failures, errors or skips. The reviewers also checked simulated end-to-end transport, bounded resource monitoring, failure handling without automatic retries, and a rehearsal of the blinded evaluation workflow. Three earlier QA findings were resolved within this preparation scope.

In the subsequent live pilot described above, both reviewers cleared all 18 sequential response gates (36 reviewer decisions in total). They then independently scored the 12 shuffled comparison responses before the experimental condition mapping was revealed. This is additional evidence about the evaluation process, not a separate inference run or a new model-accuracy result. The 75-test result belongs to the historical preparation harness, not the consolidated game engine. Broader memory acceptance, long-horizon behavior and integrated runtime validation remain open.

### Interpretation and next steps

Structured memory is a candidate for further testing, not a proven superior representation. Re-exposure and input length differ between conditions, and four paired scenarios cannot support statistical generalization. Persistent memory, long-horizon recall, autonomous character interactions and integrated runtime isolation remain unvalidated by this pilot. The broader memory validation milestone remains open.

The next research direction is to separate actual receipt of information, subjective belief, authorized retrieval and audience-specific disclosure, then evaluate these boundaries before expanding autonomous dialogue. This is planned work, not a claim of production readiness.

## Engineering validation — 2026-12-07

- Standalone memory projection candidate: independent mock QA passed, 37/37 direct tests and 210/210 candidate regression tests. The original engine passed 48/48 tests. The mock evaluated 16 samples across six axes, with no live model calls. These results do not establish semantic recall or production isolation.
- Isolated PostgreSQL 17 prototype: 9/9 real-database tests and four additional diagnostic probes completed. Coverage included atomic commits, idempotent replay, concurrent sessions, rollback, restart and connection interruption. One diagnostic reproduced a limitation rather than demonstrating a defense. Independent approval was conditional on a narrow local operating scope; broader recovery and product integration remain open. A separate candidate passed 174/174 regression tests.
- Cognition and autonomous dialogue: draft architecture revised following independent design criticism. Multi-turn conversations, off-screen interactions, bounded scheduling, player intervention and subjective state transitions are design goals, not shipped features.
- Gameplay presentation: proposed data-driven diorama navigation, point-and-click room views and layered cinematic dialogue. Asset consistency, device compatibility and runtime integration remain untested.

Test totals refer to separate pinned candidates and must not be added together. No release readiness is claimed.

## Observability and emergent-event research — 2026-12-07

An independent design audit of the observability and emergent-event testing architecture passed after a second review. Ten findings from the first review were addressed; this is document-level QA, not runtime validation.

The reviewed design separates authoritative state changes from diagnostic records, distinguishes model-reported rationales from engine-confirmed evidence, and represents causal dependencies separately from chronological order. A read-only developer observer is planned to trace character memory, beliefs, relationships, dialogue, proposed actions and committed events without influencing gameplay.

Three experimental operations are distinguished: deterministic replay of committed events, model re-execution (which may produce different results), and isolated branching from a snapshot. The planned synthetic evaluation compares no player intervention, minimal intervention, repeated initial conditions and alternative player actions, with invariant checks throughout. An absence of emergent events is a valid outcome; scripted branches and dialogue-only variation do not count as evidence of emergence.

The next step is staged integration with the cognition and scheduling architecture, followed by deterministic mock evaluation and separately bounded local-model probes. The observer, replay integration, branching and emergent-event simulations have not yet been implemented or executed under this design. No new inference results or production-readiness claims are made.

## Cognition design review — 2026-12-07

The third revision of the autonomous cognition and dialogue design passed independent document-level QA. The review confirmed resolution of five previous blocking findings and five recommendations, with no recurrence of the 22 findings from the initial review in the static document comparison. Three further quality recommendations remain for technical refinement. This is a design milestone, not a runtime regression result.

The design retains multi-turn NPC conversations and off-screen interactions, with bounded scheduling, explicit game-time semantics and atomic validation of proposed state changes. Integration with the observability architecture has since passed a separate independent document-level review. A small local technical probe is being prepared to measure structured-output reliability, request size, latency and cancellation behavior before fixing runtime budgets. The integrated revision and probe are not yet independently cleared for execution; no new model calls or performance measurements are claimed.

The integrated cognition, scheduling and observability specification subsequently received an independent design QA pass after successive conditional reviews. The earlier independent review recorded 15 findings; the final revision had no outstanding findings in the three higher-priority categories and retained five low-priority recommendations for policy refinement. The review covered bounded scheduling, measurement of actual committed progress rather than attempted work, and separation of diagnostic observation from authoritative gameplay. This is a static design milestone, distinct from the offline inference preflight below. Live execution remains blocked pending operational evidence; neither runtime scheduling behavior nor final performance budgets have been validated.

## Offline inference preflight — records consolidated 2026-12-19

An isolated technical preflight candidate was preserved in the December 19 repository consolidation. It uses synthetic inputs and deterministic simulation to prepare controlled experiments on structured outputs, token accounting, cancellation and bounded inference scheduling.

| Recorded validation | Result |
| --- | --- |
| Earlier candidate, independent QA | 16/16 mock tests, 173/173 Studio regression tests and 48/48 legacy tests reproduced |
| Revised candidate, independent QA reproduced | 19/19 mock tests, 173/173 Studio regression tests and 48/48 legacy tests passed |
| Simulated transport cases | 32; no real inference requests |
| Offline rendered-input measurement | 18 distinct rendered inputs across 32 cases; 105–3,070 tokens |

The earlier candidate received conditional independent approval for offline preparation only. A separate independent QA record for the revised, pinned candidate confirms a pass within the mock and static-counting scope, with six non-blocking follow-up recommendations. This updates the previously reported developer-only result. Offline token counts were measured using a local tokenizer, not the inference server. Simulated cancellation and scheduling events do not demonstrate real server behavior, model quality or production reliability. The test totals belong to separate historical snapshots and are not additive; the consolidation did not establish a new full-regression result.

Live execution remains on hold. Next steps are validation of server-side token accounting and observable completion, and confirmation of bounded resource use before any controlled live-model experiment. The independent offline pass is not approval for live execution.

## NPC evaluation adapter — offline transport and review workflow (records consolidated 2026-12-19)

Separate from the inference preflight above, an experimental local-model evaluation adapter extends the standalone memory-projection mock with simulated HTTP transport, bounded execution and staged reviewer decisions. The historical development report records the following results:

| Validation | Initial adapter candidate | Revised adapter candidate |
| --- | ---: | ---: |
| Combined targeted adapter and projection tests | 74/74 | 80/80 |
| Studio offline regression | 247/247 | 253/253 |
| Legacy engine regression | 48/48 | 48/48 |

The revised candidate also completed 16 simulated HTTP generation requests, 32 staged review decisions and 32 blinded-review records. These used synthetic inputs and mock responses, not a language model or human quality judgments. The default live-execution entry point remained on hold. No real inference-server requests, model generations or external API calls were made in this validation.

The revised results are developer-reported follow-up checks after independent QA feedback, not a final independent QA pass. These are separate historical snapshots; their test counts are not additive and do not establish a fresh regression result for the consolidated repository. Independent reproduction of the revised candidate, live-host validation and semantic recall and persona assessment remain next steps. The live memory acceptance milestone remains blocked.

## Durable event receipts and audience-aware replay — design QA (records consolidated 2026-12-19)

Two separate independent document reviews are recorded. The revised reception and audience-permission contract resolved two required findings and two recommendations from its earlier conditional review. The subsequent detailed persistence and replay design passed all eight predefined review criteria, with zero required corrections.

The reviewed architecture separates committed game events, delivery receipts, subjective beliefs and disclosure authorization. Its design goals include atomic persistence, idempotent replay, authorization-aware response projection, recovery semantics and compatibility with existing regression fixtures.

These are design-level findings, not eight runtime tests. They do not establish production durability, recovery performance, authorization isolation or live-model correctness. The separate database prototype has its own narrower validation scope. Integrated implementation and independent fault-injection and recovery tests remain future work.

## Deterministic NPC information-transfer QA — historical 2026-12-05 checkpoint

A separate independent offline QA run exercised the early deterministic NPC transfer mock using synthetic fixtures and existing engine tests. All seven selected test nodes passed (zero failures, errors or skips); the report decomposes those tests into 16 passing scenario checks. The 16 checks are not 16 separately executed tests.

Within that limited fixture scope, the review covered recipient and session separation, preservation of information provenance, authorization of predefined statements, idempotent request replay, and atomic rejection of invalid proposals. No local or remote model calls were made, and no source or fixture changes were required for the review.

This was a scoped historical regression check, not a full-suite run or validation of the current integrated engine. The broader NPC cognition evaluation remained conditional: free-form semantic recall, long-horizon memory and integrated runtime behavior were not established by this mock. Those capabilities require separate validation. The result does not change the failed live-memory acceptance gate or establish production isolation.

## Local inference runtime compatibility — historical 2026-12-04 checkpoint

A separate developer-led experiment evaluated an alternative local inference runtime on Apple Silicon as a candidate for NPC research. The source build, small synthetic Metal fixture, local HTTP interfaces, streaming and model unloading were exercised. The fixture used random weights, not a production language model.

| Recorded validation | Result |
| --- | --- |
| Initial core test suite | 102 passed, 3 skipped, 1 failed; the failed loopback test passed on a separate permission-adjusted rerun |
| Device test suite | 32 passed, 5 skipped, 1 failed (test hostname resolution) |

The skipped checks concerned Vulkan. The separate local HTTP experiment succeeded, but it does not turn the device suite into a clean pass. Native structured-output requests were also rejected in the tested runtime configuration. A full 35B-class model comparison was not completed, and larger models were not executed. These historical results are developer-reported, not independent QA or a new regression of the current game.

The alternative runtime was retained as a research candidate rather than integrated into the NPC evaluation path. Next steps are controlled full-model comparisons, structured-output compatibility checks, and engine-side semantic validation before adopting another backend. No throughput, Korean dialogue quality, long-session stability or release-readiness claim is made for this alternative runtime.

## Deterministic transition engine — historical 2026-12-04 integration

An early versioned case-runtime milestone separated the new dynamic transition engine from the legacy execution path. The merged candidate introduced declarative state and relationship changes, evidence lifecycle management, bounded event scheduling, revision-pinned sessions and atomic request replay. NPC proposals used a deterministic mock rather than a language model.

The development report records 173/173 Studio regression tests (up from an 88-test baseline) and 48/48 legacy tests passing, with no failures, errors, skips or exclusions. Four final regression tests covered revision round-trip compatibility, retry and replay after a response-generation failure, and two types of conflicting event transitions that must roll back. One compatibility test failed before the correction and passed afterward. Case conversion and protected baseline fingerprint checks also passed.

A separate final code review accepted the corrected candidate, but did not independently execute its tests. This is historical, developer-reported evidence from the merged in-memory runtime milestone, not a new full-suite run or a dedicated security assessment. Live inference, browser play, durable recovery and full ending reachability were outside that milestone's validation scope. The later engine and browser milestones have separate validation records; their test counts are not additive.
