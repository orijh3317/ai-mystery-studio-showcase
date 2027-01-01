# Architecture

[Home](../README.md) · [NPC memory](npc-memory.md) · [Observer](observability.md)

## Core responsibility boundaries

```mermaid
flowchart TD
 P[Player and NPC interactions] --> E[Game engine]
 E --> M[Scoped NPC context]
 S[Character-specific memory] --> M
 M --> L[Language model]
 L --> A[Dialogue and action proposals]
 A --> V[Engine validation]
 C[Established case facts] --> V
 V --> W[Committed world events]
 W --> R[Authorized observations]
 R --> S
 W -. diagnostic records .-> O[Read-only Observer]
```

This is the logical architecture, combining integrated components and design targets. Model output is a proposal rather than authoritative state. Established case facts must remain protected; later events can evolve only within approved rules. Receiving information, believing it, recalling it and being authorized to disclose it are distinct operations.

## Status as documented December 31, 2026

| Component | Integrated or tested | Remaining validation |
| --- | --- | --- |
| Deterministic engine | Case packages, bounded state transitions, evidence handling, session-scoped API; historical local HTTP QA | Independent rerun on latest browser baseline |
| NPC cognition | Relationship-sensitive reactions, observation-aware and hybrid crisis decisions; deterministic prototype tests | Long-horizon live memory, persona and knowledge boundaries, autonomous behavior in controlled live sessions |
| Browser runtime | Shared rules, interchangeable model backends and cinematic UI integrated; 48-turn game and ending collection added | Real-device Safari, PWA, production deployment |
| Observer | Local diagnostic journal for new browser/CLI sessions | Full causal analysis, controlled replay/fork and emergent-event experiments |
| Persistence | Isolated PostgreSQL 17 prototype: 9/9 tests, four diagnostic probes, conditional independent QA | Durable recovery and product integration |
| Model runtime | Historical Gemini browser prototype, local Ollama experiments, and reported GPT-backed 48-turn completions motivating a revised inference budget | Controlled cross-model comparison on a fixed current build; independent verification of long-session behavior |

No overall production-readiness or security assurance is claimed. The latest developer-reported regression and caveats are recorded in the [development log](development-log.md).

## Design targets

Bounded scheduling prioritizes player interactions while allowing NPC multi-turn exchanges and off-screen interactions. Authoritative game time, interruption and inference budgets require controlled runtime measurements. Case-specific visual manifests and reusable presentation layers are intended to support additional cases; not a validated asset pipeline.

Persistence research uses PostgreSQL, SQLAlchemy Core, psycopg and Alembic in an isolated prototype. Atomic commits, idempotency and session concurrency have narrowly scoped evidence; broader recovery is not established. Deterministic replay, model re-execution and branching from snapshots are separate operations, not equivalent guarantees.

[Original architecture snapshot](archive/2026-12-30/docs/architecture.md)
