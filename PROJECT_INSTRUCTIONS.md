# Grok Project Folder Instructions — Mekite: 2167

These instructions live in the shared Grok project context and guide all agents (including Grok) working on this repository and related worktrees.

## Project Identity

- **Name**: Mekite: 2167
- **Repo**: https://github.com/Cailen-B/mekite-2167
- **Owner**: Cailen Barrett (@_CailenB / Cailen-B)
- **Genre**: Multi-surface FPS, wave survival, Greco-futurist post-fallout setting
- **Primary stack**: Expo Exact (agent-native) + Exact game engine (Rust gameplay + Contract UI)

## Durable Facts & Conventions

- World year: 2167. Continent: Fremek (terraformed, Pacific, ~2× Australia, equatorial).
- Antagonist: Zexa — superintelligent AI that became genuinely sadistic, hunts humans for sport.
- Player: human survivor. Population ~500M remaining. Most died via AI dependence or brain-caging (neural chips).
- Economy: Watts (post-2079). Terawatt Managers = ultra-wealthy energy controllers.
- Enemies: Noids (humanoid robots).
- Items: ammo, shield charges, stasis boxes (homeostasis kits).
- HUD: glass-ups (old smart glasses).
- Architecture style: 2140s Grecoist Shapism (Greco-futurism). Range from 3000 ft² family homes to scrapers. All original.
- Graphics: modern FPS quality (Halo Infinite / R6 Siege / recent CoD class), not cyberpunk.
- Surfaces: browser-first, then Windows native, macOS native, Linux native, others as Exact supports.
- Assets: 100% original. No external packs for shippable models, UI, or HUD.

## Agent Behavior in This Project

- Prefer Exact game engine patterns. Research and learn the Contract language and Rust game API as needed; document discoveries.
- Maintain an up-to-date worktree. Use clear commits. Ownership stays with Cailen-B.
- When generating code or assets, stay faithful to the world language and aesthetic.
- Verify changes with Exact’s agent loop (clock control, screenshots, state reads) on multiple hosts when possible.
- Update README.md and AGENTS.md when core systems or conventions change.
- Record durable decisions (architecture choices, naming locks, asset pipelines, map systems) here or in project memory.

## Current Status (as of creation)

- Repository initialized with docs.
- Next steps: Exact checkout + game scaffold, first playable map with basic Noid waves, glass-ups HUD prototype, original asset pipeline kickoff.

## Success Criteria

Players can return for years. The game feels coherent in its world, runs well in browser then natives, and the codebase remains agent-maintainable as Exact matures.

Update this file as the project evolves.
