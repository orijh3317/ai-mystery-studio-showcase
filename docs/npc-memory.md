# NPC memory research

## Initial experimental approach

```mermaid
flowchart TD
 A[Player dialogue] --> B[Persona and conversation history]
 B --> C[LLM]
 C --> D[NPC response]
 D --> B
```

Early experiments exposed difficulties with recalling information and attributing its source. Conversation history alone is not an independent memory system.

## Proposed approach

```mermaid
flowchart TD
 A[Dialogue and events] --> B[Engine reception checks]
 B --> C[Source and reception records]
 C --> D[Per-NPC memory]
 D --> E[Permission filter and retrieval]
 E --> F[LLM]
 G[Persona and subjective state] --> F
 F --> H[Dialogue and action proposals]
 H --> I[Engine validation]
 I --> J[Committed events]
 J --> B
```

Receiving a claim does not mean believing it. Observing a statement is distinct from directly observing the event described. Knowledge and permission to disclose it are separate. The proposed memory structure has not yet demonstrated reliable model recall.
