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

Names and culture have shifted. Neural chips replaced phones; most people who had them were “brain-caged” (psychologically toyed with via backdoors) — ~60% of the population went out that way. No cyberpunk holograms or 2080s cyberdigitalist aesthetics. Graphics target modern FPS quality (last 5–6 years: Halo Infinite, R6 Siege, CoD).

## Tech Stack

**Unity 6** (C#).

- **Native platforms** (first-class, higher quality): Windows, macOS, Linux — HDRP where appropriate.
- **Browser**: WebGL 2 / WebGPU export with quality tiers for reasonable load times and playability. Browser-to-browser cross-play only.
- **Multiplayer**: Authoritative dedicated servers for native cross-play. Isolated or platform-gated sessions for browser cross-play. Netcode for GameObjects + Unity Gaming Services (or equivalent).
- **Maps**: Large streaming worlds via Addressables. Expansive but detailed with environmental storytelling (home layouts, props, narrative density). Agent-built from text guidance + reference images.
- **Assets**: 100% original — 3D models (guns, player, Noids, furniture, buildings, foliage, vehicles, skybox), UI, HUD. No third-party packs.
- **Agent-centric**: C# codebase designed for coding agents to maintain, extend, and verify.

## Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/Cailen-B/mekite-2167.git
   cd mekite-2167
   git lfs install
   git lfs pull
   ```
2. Open in Unity 6 (Unity Hub). The project uses standard Unity folder structure.
3. Install required packages via Package Manager (Addressables, Netcode for GameObjects, etc. as added).
4. For worktrees: use `git worktree add ../mekite-2167-feature-xyz feature/xyz` for parallel agent work. See AGENTS.md for conventions.

See [AGENTS.md](./AGENTS.md) for full agent and contributor instructions.

## Vision

This is not a quick demo. It is a returnable game with deep world consistency (watts economy, Grecoist Shapism architecture, shifted nomenclature, Zexa as a genuine antagonist). All assets original. Built so the codebase stays maintainable and evolvable for years, with natives feeling first-class and the browser version solid and cross-playable among browsers.

Repo: https://github.com/Cailen-B/mekite-2167
