# Narrative AI DM Engine

Multiplayer tabletop-style RPG engine where an AI Dungeon Master runs a shared campaign for several players. The engine owns reality and keeps the game consistent, fair, and responsive; the model only proposes.

## Core principle
The engine owns the world state. The AI interprets free-text player turns and drafts narration. A deterministic rules engine validates every proposed change before it is applied. Items move, time passes, and scenes change only when the player’s words authorize it.

## Architecture
Five frozen contracts:
- **Action** — structured player intents parsed from free text
- **Event** — append-only record of what actually happened
- **Knowledge** — who knows what (prevents information leaks)
- **Campaign Package** — portable bundle of world, characters, and rules
- **Recovery** — safe resumption after errors or dropped connections

## Notable features
- Clause-level parsing of who is acting and what they requested
- Single commit-point ownership and availability checks
- Bounded model usage (one interpretation per turn; duplicates never double-apply)
- Behavioral policies for pacing, consistency, and player agency

## Status
Active development in TypeScript / Node.js. Work proceeds through provisional candidate builds that are checked by hash-frozen offline regression suites before adoption. Live multiplayer play is a gated future milestone.

## Grok usage
Developed and maintained with Grok Bots (including a dedicated Narrative AI DM Engine agent). Exploring Grok API / Grok Build integration for turn interpretation and narration generation.