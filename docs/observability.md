# NPC Observer

[Home](../README.md) · [Architecture](architecture.md)

## Integrated milestone — December 27, 2026

The browser and command-line development baseline integrated a local, model-independent observation journal for new sessions. It records character state, acquired memories and event provenance for developer analysis, separately from player-facing logs. It distinguishes engine-managed state from emotional expressions in dialogue and does not feed observations back into model context or game decisions.

Targeted developer regression checks covered browser initialization and separation from player-facing logs. Recording is best-effort: a write failure should not interrupt gameplay, and missed observations may not be recoverable. Private journal contents are not published. The integration review was automated, not an independent runtime or security review; a new combined full-suite run was not claimed at that checkpoint.

## Why this matters

The journal can support assessment of information propagation, state transitions and proposed versus committed actions. An observation is not evidence of a model's hidden reasoning. Model-reported reasons must be distinguished from engine-confirmed evidence.

## Research directions (not validated)

- Deterministic replay of committed events versus stochastic model re-execution and isolated branching.
- Causal dependency analysis separately from chronological order.
- Compare no-player intervention, minimal intervention, repeated initial conditions and alternative actions.
- Separate scripted branches and dialogue-only variation from new committed events. An absence of emergence is a valid experimental result.

The December 7 design QA passed after ten earlier findings were addressed. This was a document-level review, not runtime causal analysis or proof of emergence. A spoiler-free Observer demonstration and sanitized evaluation examples are planned.

[Original design record](archive/2026-12-30/docs/development-roadmap.md#observability-and-emergent-event-research--2026-12-07) · [Original integration record](archive/2026-12-30/README.md#browser-interaction-and-npc-observability--2026-12-27)
