# AI Mystery Studio

**A multi-agent mystery game and experimental environment for evaluating LLM behavior.**

[한국어](README.ko.md) · [Architecture](docs/architecture.md) · [Model evaluation](docs/model-evaluation.md) · [NPC memory](docs/npc-memory.md) · [Observer](docs/observability.md) · [Development log](docs/development-log.md)

## Why this project exists

Players investigate mysteries through free-form conversation, rather than selecting predefined dialogue. Each character has a separate perspective, memory, relationships and goals. The research question is whether language models can maintain those distinctions across extended interactions while a deterministic engine preserves the consistency of the world.

The project explores AI behavior in an evolving environment, not just the quality of isolated prompts. A data-driven game engine provides a controlled setting for evaluating recall, source attribution, persona consistency, action validity, and the consequences of model failures.

## Architecture

```mermaid
flowchart TB
    G["Interactive Mystery Game"]
    C["NPC Cognition"]
    W["World Engine"]
    O["Observer"]
    L["Multi-model LLM Runtime"]
    V["Evaluation · Replay · State Integrity"]
    G --- C
    G --- W
    G --- O
    C --- L
    W --- L
    O ~~~ L
    W -. "read-only observations" .-> O
    L --- V
    classDef layer fill:#64748b,stroke:#475569,color:#fff
    class G,C,W,O,L layer
```

Conceptual component map, not a literal call graph. The model proposes dialogue and actions; the world engine validates and commits state changes. The Observer records diagnostic information without feeding it back into gameplay. Evaluation and replay include both implemented checks and research plans; see [implementation status](docs/architecture.md).

## Current milestone — December 31, 2026

| Area | Publicly documented status |
| --- | --- |
| Browser game and rule engine | Integrated 48-turn gameplay, ending collection, revised timing and evidence interactions; not deployed |
| NPC cognition | Relationship-aware reactions and hybrid decisions integrated; live-model autonomy remains unvalidated |
| Observer | Model-independent local observation journal integrated; causal analysis and full replay evaluation remain research goals |
| Regression | Developer-reported 1,782 Python tests passed on the latest candidate; browser checks included timing-sensitive reruns |
| Evidence and recovery | Bounded proof-path, evidence custody and simulated fault-recovery checks; included in existing regression totals |

Automated review was incomplete or had unresolved findings across the milestone. Independent runtime QA, physical-device checks and controlled live-model validation of the final build remain open. Test totals from different snapshots are not additive. See the [development log](docs/development-log.md) for validation scope and limitations.

## Selected model evaluation evidence

### Extended live-model sessions

December 31 development reports record three GPT-backed playthroughs reaching endings in the expanded 48-turn game. A follow-up reports two completed sessions with 375 and 387 recorded model calls, motivating a revised inference budget; overlap with the three sessions is unconfirmed. The exact live build and model configuration are not established. This is not a controlled benchmark or independent QA.

A separate Gemini browser prototype completed three 36-turn sessions on December 17–18.

| Metric | Recorded range |
| --- | --- |
| Model calls per session | 245–268 |
| Estimated inference cost | $0.2234–$0.2477 |
| Mean action wait | 1.19–1.32 s |
| p95 action wait | 3.03–4.44 s |

These are developer-reported measurements of a historical prototype, not an independently reproduced benchmark of the current build. Costs are estimates; action waits are not model-only latency. Completion does not prove dialogue quality.

### Memory is not the same as provenance

A small local pilot compared three memory representations across four paired scenarios. Correct recall and explicit source attribution together were 2/4 for conversation history, 3/4 for structured JSON and 1/4 for natural-language projection. A different diagnostic completed 20/20 model calls but recovered only 4/16 requested values and met the combined criterion in 1/8 probes.

These results motivate better evaluation rather than prove a superior representation. The original live-memory acceptance gate failed; long-horizon recall and integrated isolation remain open. [Methods, failure analysis and limitations](docs/model-evaluation.md).

## Proposed evaluation workload for new models

Use a fixed synthetic case and consistent prompts, generation settings and starting state to measure:

- Memory and source attribution across repeated interactions.
- Persona consistency and knowledge boundaries between characters.
- Semantic validity of structured action proposals, with engine-side rejection of invalid actions.
- Autonomous interactions, distinguishing committed events from attempted actions and scripted branches.
- End-to-end latency, token use, estimated cost and recovery from model errors.

This is a proposed model-evaluation protocol, not evidence of completed cross-model benchmarking or Grok validation.

## Scope and reproducibility

This public showcase contains technical summaries and design documentation, not private game code, story content or raw logs. The reported experiments have different scopes: mock tests, developer measurements, separate reviews and independently rerun tests are not interchangeable. Reviewer identity/type is not established for every historical QA record. No runnable public game, public benchmark harness or independently verified current release is claimed.

[Roadmap](docs/development-roadmap.md) · [Preserved original records](docs/archive/2026-12-30/README.md)

