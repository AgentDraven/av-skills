# Engines: the 1:1 wrapper map

Every AV skill in this repository wraps exactly one merit-* engine skill in [AgentDraven/merit-agent-skills](https://github.com/AgentDraven/merit-agent-skills). The wrapper is scaffolding; the engine does the work. Calls pass through the ms-auth registration layer, and every run writes a metrics line.

| AV wrapper (this repo) | Merit-* engine (merit-agent-skills) | Engine status | AURAVYBE course |
|---|---|---|---|
| av-need-finder | merit-need-finder | To be authored | Get Hired with AI |
| av-value-mapper | merit-value-mapper | To be authored | Get Hired with AI |
| av-outreach | merit-outreach | To be authored | Get Hired with AI |
| av-value-map | merit-value-map | To be authored | Get Hired with AI (superseded Dec 7, 2026 by av-need-finder + av-value-mapper) |
| av-outreach-note | merit-outreach-note | To be authored | Get Hired with AI (superseded Dec 7, 2026 by av-outreach) |
| av-my-assistant | merit-assistant-setup | To be authored | Agent in an Hour |
| av-token-tracker | merit-optimize-tokens | Exists, published | ~70% Fewer Tokens |
| av-game-forge | merit-game-builder | To be authored | Build Your Game with AI |

## What the statuses mean

- **Exists, published:** the engine ships today in merit-agent-skills. The wrapper is its classroom front end: same method, sized for the course and the sitting.
- **To be authored:** the engine is on MERIT Labs' authoring list and does not exist yet. Nothing in this repo pretends otherwise. Each affected wrapper carries the full guided procedure as its scaffolding, so a class runs and students leave with the complete artifact today. When an engine lands, its wrapper calls it for the same steps, and the student-facing experience does not change.

## The rule that does not bend

One wrapper, one engine. If a course ever needs a second engine, it gets a second wrapper, named and registered the same way. Wrappers never bundle engines, and engines never ship inside this repo.
