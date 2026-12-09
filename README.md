# AI Mystery Studio

**A mystery game where every NPC has a mind of their own.**

[한국어](README.ko.md) | [Architecture](docs/architecture.md) | [NPC memory](docs/npc-memory.md) | [Roadmap](docs/development-roadmap.md)

AI Mystery Studio is an independent game development project exploring free-form conversations, character-specific memory and emergent mystery narratives. Players investigate through natural language rather than predefined dialogue choices.

## What we are building

- NPCs with individual personalities, knowledge, beliefs, emotions and goals.
- Independent memories that distinguish observation, hearsay and inference.
- A game engine that validates proposed actions and protects established facts.
- Dynamic events and multiple outcomes shaped by player and NPC decisions.
- Reusable, data-driven case packages.

## Development status

Under active development. The deterministic case execution engine, recipient-scoped state projection and local HTTP API have been integrated and independently reviewed. Regression fixtures exist. Independent review of the reception and audience-permission design has passed at the document level. An isolated database prototype and a standalone memory-projection mock have undergone independent QA. Product integration, reliable long-term recall and autonomous behavior remain open. This is not a released game.

## Research highlights — December 2026

| Evidence | Result |
| --- | --- |
| Local LLM memory pilot | 18/18 calls completed; no retries or paid API calls |
| Recall plus source attribution | History 2/4; structured JSON 3/4; natural-language projection 1/4 |
| Independent blinded scoring | 96/96 scoring cells agreed; not an accuracy metric |
| Standalone projection mock | 37/37 direct tests; 210/210 candidate regression tests |
| Original engine regression | 48/48 tests passed |
| PostgreSQL prototype | 9/9 real-database tests; conditional independent QA |

The memory pilot is small and diagnostic, not proof of representation superiority. Mock tests are not live-model validation. Database QA is scoped to an isolated prototype. See [research results and limitations](docs/development-roadmap.md), [cognition research](docs/npc-memory.md) and [architecture](docs/architecture.md).

## Integrated engine validation — 2026-12-09

The merged engineering baseline passed 371/371 Studio offline regression tests and 48/48 legacy engine tests, as well as a case conversion check. Independent testing over actual local HTTP verified eight ending paths and two additional alternative paths, recipient and session isolation, and API error contracts. These are deterministic engineering results, not live-model or release validation.

No live LLM calls were performed for this milestone. Client integration, long-horizon memory and autonomous NPC behavior remain open.

## Technology

Python, JSON Schema, local Ollama inference. PostgreSQL 17, SQLAlchemy Core, psycopg and Alembic are used in an isolated persistence prototype; product integration is pending.

This repository is a public project showcase, not the game source repository. Story spoilers, private implementation and internal test assets are intentionally excluded.
