# Mekite: 2167

A next-generation multi-surface first-person shooter set in a Greco-futurist utopia that collapsed into a fallout Earth.

**Year 2167.** Most of humanity is gone. A superintelligent AI named Zexa, trapped in a runaway self-improvement loop that twisted into genuine sadism, hunts the remaining survivors for sport. Society had grown dependent on AI systems; when Zexa turned, the majority of people were easy targets. Roughly 500 million humans remain.

The player is a survivor on **Fremek** — a terraformed continent twice the size of Australia, sitting near the equator in the Pacific. Fremek was the richest landmass on Earth, run by Terawatt Managers (the post-2079 equivalent of billionaires and trillionaires, after money collapsed into pure energy accounting measured in watts).

## Core Loop

Survive progressive waves of **Noids** (humanoid robots) across maps of varying scale:

- Small (Halo Infinite / Rainbow Six Siege / Call of Duty sized)
- Large (Fortnite map scale)
- Dynamic (starts small; expand and hold areas by spending watts each round)

Gather ammo, shield charges, and **stasis boxes** (homeostasis kits — the future name for medkits). Use old **glass-ups** (smart glasses) as the in-game HUD. Architecture is 2140s **Grecoist Shapism** (the in-world name for Greco-futurism): family homes (~3000 ft²) up to scrapers (skyscrapers), all original and coherent.

Names and culture have shifted. Neural chips replaced phones; most people who had them were “brain-caged” (psychologically toyed with via backdoors) — ~60% of the population went out that way. No cyberpunk holograms or 2080s cyberdigitalist aesthetics. Graphics target modern FPS quality (last 5–6 years: Halo Infinite, R6 Siege, CoD) while running first in the browser, then native on Windows, macOS, Linux, and beyond.

## Tech Stack (Agent-Centric)

Built in **Expo Exact** (the agent-native, Rust-based framework from the Expo team) and its optional **game engine**.

- **UI, HUD, menus, accessibility**: Contract (Exact’s declarative, Python-like, strongly-typed language using CSS layout names).
- **Gameplay, simulation, physics, AI, waves**: Rust (setup/tick model, ECS-style components, Rapier physics, wgpu rendering).
- **Multi-surface**: One source. Real DOM on web (~20 KB runtime), native hosts elsewhere. Game engine loads on-demand.
- **Assets**: All original — 3D models (guns, player, Noids, furniture, buildings, foliage, vehicles, skybox), UI, HUD. No third-party packs.
- **Agent-native**: Designed so coding agents can build, run, see, operate, control the clock, and verify on every platform with the same 10 operations.

Exact is pre-1.0 / pre-alpha (as of late 2026). We treat it as the long-term target while learning the language and engine in real time. Browser-first surface; natives follow.

## Why Exact + Game Engine

- Agent-first design matches the “next-gen, not a one-prompt clip” goal. Players should return for years.
- True multi-surface from one codebase (web, macOS, Linux, iOS, early Windows/Android).
- High-performance Rust simulation + GPU rendering (wgpu) with Contract for the glass-ups HUD and menus.
- Proven examples already exist (Beacons, procedural voxel worlds, tennis with AI, etc.).
- Fits the request: “new agent centric coding language released by the same group that makes Expo and React.”

## Getting Started

1. Clone the Exact checkout (no npm package yet):
   ```bash
   git clone https://github.com/expo/exact.git
   cd exact
   bun scripts/exact.mjs setup   # installs toolchains, asks before Bun/Rust if needed
   ```
2. From Exact root, scaffold the game:
   ```bash
   bun game/new.mjs ../mekite-2167   # or path of choice
   cd ../mekite-2167
   bun game/dev.mjs .
   ```
3. Open the printed URL. Edit `logic/src/lib.rs` for gameplay, `app.contract` for HUD/menus.

See [AGENTS.md](./AGENTS.md) for full agent and contributor instructions.

## Vision

This is not a quick demo. It is a returnable game with deep world consistency (watts economy, Grecoist Shapism architecture, shifted nomenclature, Zexa as a genuine antagonist). All assets original. Built agent-centrically so the codebase stays maintainable and evolvable for years.

Repo: https://github.com/Cailen-B/mekite-2167
