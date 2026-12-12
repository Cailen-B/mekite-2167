# AGENTS.md — Instructions for Coding Agents

This project is **Mekite: 2167**, an FPS built in **Unity 6** (C#). Agents (Grok, Claude Code, Codex, Cursor, etc.) are first-class citizens.

## Core Rules

1. **Stack is Unity 6.** Gameplay, simulation, UI, HUD, maps, and multiplayer live in C# and Unity assets. Prefer clear, agent-readable code over clever one-liners.
2. **Natives are first-class.** Windows, macOS, and Linux builds should feel higher quality than the browser version. Use platform-specific quality settings, HDRP for desktop where it helps, and lighter tiers for web.
3. **Browser is secondary but solid.** WebGL/WebGPU export with reasonable load times. Browser-to-browser cross-play only. No requirement for native ↔ web cross-play.
4. **All assets are original.** Generate or design shippable 3D models (FBX/glTF), textures, UI, HUD elements, skybox, foliage, furniture, buildings, weapons, Noids, player. Never pull random asset packs as final art.
5. **Preserve world language.**
   - Noids = humanoid robots
   - Stasis boxes = homeostasis / medkits
   - Watts = energy currency / economy (Terawatt Managers)
   - Glass-ups = smart glasses = HUD
   - Grecoist Shapism = 2140s Greco-futurist architecture style
   - Fremek = terraformed Pacific continent
   - Brain-caged = neural chip psychological backdoor deaths
   - Zexa = the sadistic superintelligence antagonist
6. **Maps are detailed and expansive.** Environmental storytelling matters (home layouts, props on coffee tables, narrative density). Agent builds maps from plain text guidance + reference images. Use Addressables and streaming for large maps.
7. **Multiplayer from the start.** Authoritative dedicated servers for native cross-play. Separate or gated sessions for browser cross-play. Use Netcode for GameObjects or equivalent.
8. **Git worktree ready.** Prefer short-lived feature branches and git worktrees for parallel agent work. Keep main clean and deployable. Use Git LFS for binary assets.
9. **Graphics target**: modern FPS quality comparable to Halo Infinite, Rainbow Six Siege, recent Call of Duty — not cyberpunk holograms or 2080s cyberdigitalist style. Clean Greco-futurist forms.

## Project Structure (Expected)

```
Assets/
  Scripts/              # Gameplay, player, Noids AI, waves, economy, multiplayer
  Prefabs/
  Scenes/
  Art/                  # Original models, textures, materials (LFS)
  UI/                   # Glass-ups HUD, menus
  AddressableAssetsData/
Packages/
ProjectSettings/
.gitignore
.gitattributes          # LFS rules
```

## Workflow for Agents

- Clone with LFS: `git lfs install && git lfs pull`.
- Open in Unity 6. Use text serialization for scenes/prefabs where possible.
- Create feature branches and worktrees for parallel work: `git worktree add ../mekite-2167-feature-name feature/name`.
- After meaningful changes, verify on native (at least one desktop) and web when relevant.
- Commit with clear messages. Prefer small, verifiable increments.
- When adding features (new map region, Noid variant, watt expansion, weapon), update both simulation and HUD consistently.
- Document new world terms or mechanics in this file or README if they become core.

## Long-Term Goals

- Playable wave survival with progressive difficulty.
- Multiple map scales and dynamic expansion via watts.
- Coherent original asset pipeline (player, Noids, architecture from family homes to scrapers) with dense environmental storytelling.
- Returnable for years: systems, not just content drops.
- Fully agent-maintainable codebase with clean native + browser builds and cross-play.

## What Not to Do

- Do not use third-party asset packs as final art.
- Do not assume modern cultural names or tech (phones, cyberpunk tropes) persist.
- Do not force native-web cross-play if it compromises quality or architecture.
- Do not commit Library/, Temp/, or other generated folders.

Update this file as the project evolves.
