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

Under active development. A deterministic case engine and regression fixtures exist. Independent review of the reception and audience-permission design has passed at the document level. Persistent memory, retrieval, model recall and autonomous behavior still require implementation or validation. This is not a released game.

## Technology

Python, JSON Schema, local Ollama inference. PostgreSQL is the proposed direction for persistent multi-user storage; implementation is pending.

This repository is a public project showcase, not the game source repository. Story spoilers, private implementation and internal test assets are intentionally excluded.
