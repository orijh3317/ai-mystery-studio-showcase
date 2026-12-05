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
