# Development roadmap

| Milestone | Status |
| --- | --- |
| Data-driven deterministic case engine | Initial implementation and regression testing completed |
| Reception and audience permission contract | Design review passed |
| Persistent storage and replay | Implementation pending |
| NPC memory retrieval and source recall | Further implementation and validation required |
| Beliefs, emotions and relationships | Planned |
| Autonomous NPC interactions | Planned |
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

### Interpretation and next steps

Structured memory is a candidate for further testing, not a proven superior representation. Re-exposure and input length differ between conditions, and four paired scenarios cannot support statistical generalization. Persistent memory, long-horizon recall, autonomous character interactions and integrated runtime isolation remain unvalidated by this pilot. The broader memory validation milestone remains open.

The next research direction is to separate actual receipt of information, subjective belief, authorized retrieval and audience-specific disclosure, then evaluate these boundaries before expanding autonomous dialogue. This is planned work, not a claim of production readiness.
