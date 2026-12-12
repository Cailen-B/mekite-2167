# AGENTS.md — Instructions for Coding Agents

This project is **Mekite: 2167**, an FPS built with Expo Exact’s game engine. Agents (Claude Code, Grok, Codex, Cursor, etc.) are first-class citizens.

## Core Rules

1. **Read Exact’s own AGENTS.md and docs/start-here.md first** when working inside an Exact checkout. This file supplements them for the game.
2. **Gameplay lives in Rust** (`logic/src/lib.rs` and related). Use the engine’s `setup` / `tick` model, components, resources, and physics. Keep simulation deterministic where possible for proofs and agent verification.
3. **UI, HUD, menus, glass-ups overlay live in Contract** (`app.contract`). Contract is declarative, indentation-sensitive, strongly typed, CSS-named for layout. No I/O, no loops that escape analysis, one typed seam to data/logic.
4. **All assets are original.** Generate or design shippable 3D models (glTF or engine-supported), textures, UI, HUD elements, skybox, foliage, furniture, buildings, weapons, Noids, player. Never pull random asset packs.
5. **Preserve world language.**
   - Noids = humanoid robots
   - Stasis boxes = homeostasis / medkits
   - Watts = energy currency / economy (Terawatt Managers)
   - Glass-ups = smart glasses = HUD
   - Grecoist Shapism = 2140s Greco-futurist architecture style
   - Fremek = terraformed Pacific continent
   - Brain-caged = neural chip psychological backdoor deaths
   - Zexa = the sadistic superintelligence antagonist
6. **Multi-surface first.** Prefer solutions that work on web (browser native), then macOS, Linux, and others. Browser is the first surface.
7. **Agent loop is mandatory.** Use Exact’s agent driver (tree, screenshot, tap, type, state, layout, logs, clock, prefer, perf). Control the clock for tests. Verify on real hosts. Write proofs (`proof.mjs`, pins) so agents can confirm behavior.
8. **Graphics target**: modern FPS quality comparable to Halo Infinite, Rainbow Six Siege, recent Call of Duty — not cyberpunk holograms or 2080s cyberdigitalist style. Clean Greco-futurist forms.

## Project Structure (Expected)

```
logic/src/lib.rs          # Gameplay, waves, Noids AI, player, economy
app.contract              # HUD (glass-ups), menus, accessibility
assets/                   # Original 3D models, textures, audio
proof.mjs / pins.json     # Agent-verifiable baselines
rust tests in logic/tests/
```

## Workflow for Agents

- Scaffold or update with `bun game/new.mjs` / `bun game/dev.mjs` from Exact root.
- Edit Rust for simulation changes; Contract for presentation.
- After meaningful changes, run proofs and agent verification on at least web + one native.
- Commit with clear messages. Keep worktree clean. Prefer small, verifiable increments.
- When adding features (new map type, Noid variant, watt expansion mechanic, weapon), update both simulation and Contract HUD consistently.
- Document new world terms or mechanics in this file or README if they become core.

## Long-Term Goals

- Playable wave survival with progressive difficulty.
- Multiple map scales and dynamic expansion via watts.
- Coherent original asset pipeline (player, Noids, architecture from family homes to scrapers).
- Returnable for years: systems, not just content drops.
- Fully agent-maintainable codebase.

## What Not to Do

- Do not introduce React, JSX, or traditional web frameworks for the game loop.
- Do not use third-party asset packs as final art.
- Do not assume modern cultural names or tech (phones, cyberpunk tropes) persist.
- Do not write code that only works on one surface if a multi-surface path exists.

Exact is still in infancy. Prefer learning and documenting engine patterns over fighting it. When the engine gains new features (soft body, better water, agentic playtesting, etc.), integrate them deliberately.
