# Monkey Engine

<p align="center">
  <img src="docs/images/banner.jpg" width="100%" alt="Monkey Stole My GPA: Bro holds up his report next to a pile of defeated monkeys">
</p>

A custom 2D C++ game engine and editor built by **Team Monkey Stackers** for the game **Monkey Stole My GPA**.

## Game Trailer

https://github.com/user-attachments/assets/e1647cb5-6a2a-466e-8c71-75f9a677c2d4

## The Game

You play as Bro, an ordinary university student racing to submit his final report and graduate. Then CatMonkey steals it. Chase the report through the subway, punch your way past the monkeys, and get your GPA back.

<p align="center">
  <img src="docs/images/combat.webp" width="640" alt="Bro uppercutting, punching and smashing monkeys in the subway">
</p>

### Moves

Move with `A`/`D` and jump with `Space`.

| `J` Combo | `K` Uppercut | `L` Smash | `Shift` Dash |
| :---: | :---: | :---: | :---: |
| ![Three-hit punch combo](docs/images/moves/combo.webp) | ![Uppercut](docs/images/moves/uppercut.webp) | ![Smash](docs/images/moves/smash.webp) | ![Dash](docs/images/moves/dash.webp) |

### Meet the Cast

<table align="center">
  <tr>
    <td align="center"><img src="docs/images/cast/bro.webp" width="128" alt="Bro running"><br><b>Bro</b></td>
    <td align="center"><img src="docs/images/cast/catmonkey.webp" width="128" alt="CatMonkey at the controls"><br><b>CatMonkey</b></td>
    <td align="center"><img src="docs/images/cast/old-man-jorkin.webp" width="128" alt="Old Man Jorkin playing music"><br><b>Old Man Jorkin</b></td>
  </tr>
</table>

<table align="center">
  <tr>
    <td align="center"><img src="docs/images/cast/lazy-monkey.webp" width="128" alt="Lazy Monkey walking"><br><b>Lazy Monkey</b></td>
    <td align="center"><img src="docs/images/cast/spray-paint-monkey.webp" width="128" alt="Spray Paint Monkey walking"><br><b>Spray Paint Monkey</b></td>
    <td align="center"><img src="docs/images/cast/crate-monkey.webp" width="128" alt="Crate Monkey carrying bananas"><br><b>Crate Monkey</b></td>
    <td align="center"><img src="docs/images/cast/sling-monkey.webp" width="128" alt="Sling Monkey walking"><br><b>Sling Monkey</b></td>
  </tr>
</table>

### Upgrades

Defeat monkeys to fill the meter, then pick a card to power up your moves.

<p align="center">
  <img src="docs/images/cards/basic.webp" width="214" alt="Epic card: basic attack damage +1">
  <img src="docs/images/cards/uppercut.webp" width="214" alt="Rare card: uppercut damage +1">
  <img src="docs/images/cards/smash.webp" width="214" alt="Rare card: smash damage +1">
</p>

### Screenshots

| | |
| --- | --- |
| ![Main menu](docs/images/main-menu.jpg) | ![Meeting Old Man Jorkin in the subway](docs/images/subway.jpg) |
| ![CatMonkey controlling the train](docs/images/catmonkey-boss.jpg) | ![Fighting on the train above the city](docs/images/train-skyline.jpg) |

<p align="center">
  <img src="docs/images/train-arena.webp" width="640" alt="Fighting waves of monkeys in the train arena">
</p>

### From Sketch to Sprite

<p align="center">
  <img src="docs/images/bro-evolution.png" width="100%" alt="Four versions of Bro, from the first sketch to the final sprite">
</p>

## Engine Features

**Core**

- Entity Component System (ECS) with layers and component reflection
- C++ hot reload: rebuilds and reloads the game logic DLL while the engine is running
- Lua scripting (Sol2)
- Physics and collision with quad tree spatial partitioning
- Keyboard, mouse, and gamepad input
- JSON serialization for levels, prefabs, tilemaps, and settings (RapidJSON)
- Firebase Realtime Database client with Google sign-in and live updates

**Graphics and audio**

- Batched OpenGL renderer with sprite sheet animation, custom shaders, and font rendering (FreeType)
- Post-processing: bloom, LUT color grading, tone mapping, vignette, chromatic aberration, film grain, and CRT emulation
- Video playback for cutscenes (pl_mpeg)
- Audio via FMOD / FMOD Studio

**Editor (ImGui)**

- Entity, prefab, and tilemap editors with undo/redo
- Animator timeline and frame animation editor
- Polygon collider editor and per-tile colliders
- Level manager, resource explorer, performance viewer, and build size analyzer

<p align="center">
  <img src="docs/images/editor.png" width="100%" alt="Monkey Engine editor with the main menu's Play button selected"><br>
  <em>Editing the main menu: entity hierarchy, live viewport, polygon collider editor and resource explorer</em>
</p>

<p align="center">
  <img src="docs/images/tilemap-editor.png" width="100%" alt="Painting tiles in the tilemap editor"><br>
  <em>Painting a new room in Level 1 with the tilemap editor</em>
</p>

<p align="center">
  <img src="docs/images/quadtree.png" width="543" alt="2,500 particles with the quad tree debug grid shown"><br>
  <em>2,500 colliding particles with the quad tree drawn on top</em>
</p>

## Project Structure

```
Engine/
  Engine/      Core engine (ECS, graphics, audio, physics, editor, scripting)
  GameLogic/   Game-specific states, components, and systems
  Assets/      Textures, sounds, fonts, shaders, levels, prefabs, settings
Dependencies/  Third-party libraries (GLFW, GLEW, GLM, ImGui, FMOD, FreeType, Lua, ...)
docs/images/   Images used in this README
tools/         Python helper scripts for asset/level maintenance
```

## Building

**Requirements:** Windows, Visual Studio 2022 (v143 toolset), x64.

1. Open `GAME.sln` in Visual Studio.
2. Pick a configuration: `Debug`, `Release`, or `Game` (standalone game build, no editor).
3. Build and run. No additional setup is needed.

To build the standalone game from the command line:

```powershell
.\build_game.ps1                  # defaults to Game|x64
.\build_game.ps1 -Configuration Release
```

Output is written to `x64/<Configuration>/`.

**Firebase (optional):** the engine and game run without it. To turn on the cloud features, copy [`firebase_settings.example.json`](Engine/Assets/settings/firebase_settings.example.json) to `firebase_settings.json` in the same folder and fill in your own Firebase project details. Git ignores that file, so your credentials stay out of the repo.

## Keybinds

| Key | Action |
| --- | --- |
| F1 | Toggle ImGui windows |
| F2 | Toggle viewport mode |
| F3 | Toggle debug visualization |
| F4 | Rebuild and hot reload game logic (editor builds) |
| F9 | Toggle post-processing |
| F10 | Toggle FPS overlay |
| F11 | Toggle fullscreen |
| P | Pause / play |
| ] | Step one frame while paused |
| Middle mouse drag | Free camera |
| Scroll | Zoom |
| Ctrl+Z / Ctrl+Y | Undo / redo |
| Ctrl+S | Save |

## Documentation

- [editorGuide.pdf](editorGuide.pdf): editor user guide
- [MonkeyStackers_ReadMe.txt](MonkeyStackers_ReadMe.txt): detailed feature list and demo states
- [projectGuide.txt](projectGuide.txt): quick build notes

## Team Monkey Stackers

| Name | Role |
| --- | --- |
| Chew Shee Yang | Product Manager, Graphics Programmer |
| Cheng Ming Xian | Technical Lead, Engine Programmer |
| Darren Chan Junxiang | Art Lead |
| Lucas Chua How Wee | Design Lead |
| Ryan Ang An Kiat | Resources Programmer |
| How Hong Chin Ryan | Architecture Programmer |
| Edison Ong Zi Ming | Tools Programmer |
| Edris Foo Qiwen | Designer |

## Copyright

Copyright © 2025 DigiPen Institute of Technology Singapore. All rights reserved.

Third-party libraries in `Dependencies/` belong to their respective owners and are covered by their own licenses.

---

<p align="center">
  <img src="docs/images/closing-monkeys.jpg" width="450" alt="The defeated monkeys in a sad pile">
</p>

<p align="center"><em>No monkeys were harmed in the making of this!</em></p>
