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

## Experimental evidence and implementation progress

See the [local memory representation pilot](development-roadmap.md#memory-representation-and-source-attribution) for paired recall and source-attribution results, including failures and limitations.

A standalone deterministic projection prototype subsequently passed independent mock QA: 37 direct tests, 16 evaluation samples across six axes and 210 candidate regression tests. It separates receipt, retrieval, authorization, model context and validated delivery. The evaluation separates actual delivered dialogue from proposed output and keeps scoring material outside model inputs. No live model calls were made in this mock validation; semantic recall and disclosure behavior still require live evaluation.

## Cognition design under review

```mermaid
flowchart LR
 R[Received experience] --> B[Subjective belief]
 B --> E[Emotion]
 E --> L[Relationships]
 L --> G[Goals]
 G --> J[Judgment]
 J --> A[Proposed action]
 A --> V[Engine validation]
 V --> R
```

The design distinguishes remembering a statement, believing it and choosing to reveal it. NPCs may disagree or conceal information without changing objective world facts. Multi-turn interactions and off-screen scenes are planned. The cognition loop and scheduling policies remain draft designs, with implementation and performance validation outstanding.
