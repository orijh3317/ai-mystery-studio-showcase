# NPC memory and information provenance

[Home](../README.md) · [Model evaluation](model-evaluation.md)

## Research problem

Conversation history alone is not independent character memory. A character may receive a statement without believing it; observation of a statement is not observation of the event it describes. Knowledge and authorization to disclose it are also different.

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

Conceptual design, not proof that every step is fully integrated. A standalone deterministic projection prototype passed 37 direct tests and 210 candidate regression tests with independent mock QA. It evaluated 16 samples across six axes, distinguishing delivered dialogue from proposals and keeping evaluation answers out of model inputs. No live inference was performed in this prototype evaluation.

## Evidence and status

- A local memory representation pilot compared history, JSON and natural-language projection using four paired scenarios. Results and exact denominators are in [model evaluation](model-evaluation.md).
- Historical acceptance experiments exposed recall and explicit source attribution failures. Successful response transport did not establish semantic correctness.
- The browser baseline integrates relationship-aware reactions and hybrid NPC decisions. The standalone cognition prototype used Mock data; live-model autonomy and robust long-term memory remain unproven.
- Design reviews of reception, persistence, cognition and scheduling have passed within their stated document-level scope. Runtime guarantees do not follow from design QA.

Next: pin a synthetic scenario and test recollection, source attribution, cross-character knowledge boundaries, persona consistency and meaningful authorized behavior with a controlled live model and blinded scoring. Do not pool different snapshots or denominators.

[Original NPC memory research record](archive/2026-12-30/docs/npc-memory.md) · [Historical research and QA](archive/2026-12-30/docs/development-roadmap.md)
