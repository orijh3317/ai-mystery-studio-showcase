# Target architecture

```mermaid
flowchart TD
 P[Player] --> E[Game engine]
 E --> M[Scoped NPC context]
 S[Independent NPC memory] --> M
 M --> L[Language model]
 L --> A[Dialogue and action proposals]
 A --> V[Engine validation]
 C[Established case facts] --> V
 V --> W[Committed world events]
 W --> R[Authorized observations]
 R --> S
```

The model proposes dialogue and actions; the engine controls committed world state. Established case facts remain immutable. Post-start events can evolve within approved game rules. Player sessions and NPC knowledge must remain isolated. This diagram describes the target, not a completed implementation.

## Persistence prototype

A separate PostgreSQL 17 prototype uses transactional state updates, idempotent request handling and session-scoped concurrency. Independent real-database QA reported 9/9 tests and four diagnostic probes, with conditional approval for a narrow local scope. Recovery guarantees beyond that scope and integration with the game engine are not established. SQLAlchemy Core, psycopg and Alembic are used in the prototype.

## Autonomous dialogue and presentation (design)

The proposed scheduler prioritizes player interactions while allowing bounded multi-turn NPC conversations and off-screen scenes. Game time, interruption opportunities and inference budgets are explicit design concerns. Latency and cancellation behavior require measurement.

The proposed browser UI separates navigation, room inspection and cinematic dialogue from the authoritative world state. Case-specific visual manifests and reusable asset layers are intended to support new cases without UI code changes. This is a design goal, not a validated asset pipeline.
