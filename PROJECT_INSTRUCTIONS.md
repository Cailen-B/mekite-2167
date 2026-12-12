# Grok Project Folder Instructions — Mekite: 2167

These instructions live in the shared Grok project context and guide all agents (including Grok) working on this repository and related worktrees.

## Project Identity

- **Name**: Mekite: 2167
- **Repo**: https://github.com/Cailen-B/mekite-2167
- **Owner**: Cailen Barrett (@_CailenB / Cailen-B)
- **Genre**: Multi-surface FPS, wave survival, Greco-futurist post-fallout setting
- **Primary stack**: Unity 6 (C#) — natives first-class (Windows/macOS/Linux), browser secondary with browser-to-browser cross-play

## Durable Facts & Conventions

- World year: 2167. Continent: Fremek (terraformed, Pacific, ~2× Australia, equatorial).
- Antagonist: Zexa — superintelligent AI that became genuinely sadistic, hunts humans for sport.
- Player: human survivor. Population ~500M remaining. Most died via AI dependence or brain-caging (neural chips).
- Economy: Watts (post-2079). Terawatt Managers = ultra-wealthy energy controllers.
- Enemies: Noids (humanoid robots).
- Items: ammo, shield charges, stasis boxes (homeostasis kits).
- HUD: glass-ups (old smart glasses).
- Architecture style: 2140s Grecoist Shapism (Greco-futurism). Range from 3000 ft² family homes to scrapers. All original. Dense environmental storytelling.
- Graphics: modern FPS quality (Halo Infinite / R6 Siege / recent CoD class), not cyberpunk. Natives higher quality than web.
- Surfaces: Native Windows, macOS, Linux (first-class). Browser with quality tiers and browser-to-browser cross-play.
- Multiplayer: Authoritative servers for native cross-play; platform-isolated or gated for browser.
- Assets: 100% original. No external packs for shippable models, UI, or HUD.
- Version control: Full Git worktree workflow. Git LFS for binaries. Short-lived feature branches. Main stays clean.

## Agent Behavior in This Project

- Prefer Unity 6 C# patterns and Addressables for large maps. Research and document Unity-specific approaches as needed.
- Maintain an up-to-date worktree. Use clear commits. Ownership stays with Cailen-B.
- Use git worktrees for parallel agent work on features.
- When generating code or assets, stay faithful to the world language and aesthetic.
- Verify changes on native and web where relevant.
- Update README.md and AGENTS.md when core systems or conventions change.
- Record durable decisions (architecture choices, naming locks, asset pipelines, map systems, multiplayer design) here or in project memory.

## Current Status

- Repository initialized and stack locked to Unity 6.
- Docs updated for native-first quality, browser balance, multiplayer, and detailed maps.
- Next steps: Unity project skeleton, Git LFS setup, first playable scene with basic Noid waves, glass-ups HUD prototype, original asset pipeline kickoff.

## Success Criteria

Players can return for years. The game feels coherent in its world, natives feel first-class, browser version is solid with reasonable load times, multiplayer works within platform groups, and the codebase remains agent-maintainable.

Update this file as the project evolves.
