---
name: gamedev
description: Load when building games or working with Phaser 3, Godot, Kaplay, or PixiJS — game architecture, game loop, scene structure, state management, rendering separation, or game data design.
version: 0.1.0
user-invocable: false
---

# Game Development Conventions

## Frameworks

- **Phaser 3** — Current default for 2D web games. Large community, good docs.
- **Kaplay (formerly KaboomJS)** — Simpler API; good for arcade-style games.
- **Godot (GDScript or C#)** — Strong 2D and isometric support. Exports to HTML5. Strong candidate for complex games.
- **PixiJS** — When you want fine-grained control over rendering for engine-like custom work.

## Architecture

- Apply the same code quality standards as any project: modularity, single responsibility, observability (score/session events).
- Separate **game logic** from **rendering**. Game state should be testable independently from the renderer.
- Design game data (maps, enemies, items, levels) as data files (JSON/YAML) separate from code — makes iteration much faster.

## Development Approach

- Start with the smallest possible playable loop. Ship it, get feedback, iterate.
- Target web as primary platform (accessible to family without installs). Mobile web secondary.
