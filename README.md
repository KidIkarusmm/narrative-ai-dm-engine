# Narrative AI DM Engine

A multiplayer tabletop RPG engine where an AI Dungeon Master runs shared campaigns. The engine owns the world state and enforces consistency, fairness, and player agency; the language model only proposes. Built and maintained with Grok Bots, with planned deeper integration of Grok API and Grok Build.

## Why this project
Most AI Dungeon Master tools treat the model as the source of truth. That produces hallucination, inconsistent rules, information leaks, and brittle multiplayer sessions. This engine inverts the relationship: the model interprets free-text player input and drafts narration, but a deterministic rules engine validates every proposed change before it can touch the world. Items move, time advances, and knowledge is revealed only when the player’s words authorize it.

## Architecture
Five frozen contracts form the stable interfaces of the system:

- **Action** — structured player intents extracted from free text (including clause-level parsing of who is acting and what they requested)
- **Event** — append-only, authoritative record of everything that actually occurred
- **Knowledge** — explicit tracking of who knows what, so narration never leaks hidden information
- **Campaign Package** — portable, versioned bundle of world, characters, rules, and state
- **Recovery** — safe resumption after errors, retries, or dropped connections

A single commit point performs ownership, availability, and authorization checks. Model usage is strictly bounded (one interpretation per turn; duplicates never double-apply). Behavioral policies govern pacing, consistency, and player agency.

## Current status
Active development in TypeScript / Node.js. Candidate builds advance only after preregistered, hash-frozen offline regression suites and independent verification. Live multiplayer play is a gated future milestone. The engine is currently exercised through dedicated Grok Bots (including a long-lived Narrative AI DM Engine agent) that maintain the architecture, run regression suites, and produce working vertical slices.

## Grok usage and next steps
- Primary development and maintenance performed by Grok Bots that hold persistent memory of the architecture and testing standards
- Planned integration of Grok API for turn interpretation and constrained narration generation inside the rules engine
- Interest in Grok Build for accelerating schema, test, and vertical-slice work
- Goal: a dependable shared-campaign experience that treats the model as a collaborator rather than an oracle

## Repository purpose
This repository currently holds the public project description. The engine source remains private while candidate builds are stabilized. The design and testing approach are fully described above.

---

*Built with Grok Bots. Exploring deeper Grok API and Grok Build integration.*