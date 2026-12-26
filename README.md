<!-- brand:top -->
![Sidescroller Template: Start your platformer here.](.github/banner.png)

![Godot 4.8](https://img.shields.io/badge/Godot-4.8-009b4c?labelColor=2e2e2e&logo=godotengine&logoColor=white) ![language GDScript](https://img.shields.io/badge/language-GDScript-009b4c?labelColor=2e2e2e) ![license MIT](https://img.shields.io/badge/license-MIT-009b4c?labelColor=2e2e2e)

**[Portfolio](https://sen.duckenclaw.eu/portfolio/godot-game-kit)**
<!-- /brand:top -->

# Sidescroller Godot Template

A 2D sidescroller starter for **Godot 4**, built on the shared
**[godot-game-kit](https://github.com/duckenclaw/godot-game-kit)** addons plus a
state-machine 2D platformer controller. Sister template to the
[FPS template](https://github.com/duckenclaw/fps-godot-template) — same shared
services, same modular-mechanics design, different genre.

## Install

The reusable kits under `addons/` are **git submodules**, so clone recursively:

```bash
git clone --recurse-submodules https://github.com/duckenclaw/sidescroller-godot-template
# already cloned without it?
git submodule update --init --recursive
```

Open in Godot 4.3+ and press F5. The demo level drops a character onto a floor
with two platforms.

## Controls (defaults)

| Action | Keys |
|--------|------|
| Move | A / D or ← / → |
| Jump | Space / W / ↑ (hold for higher; wall-jump off walls) |
| Attack | J (tap to chain a 3-hit combo) |
| Block | K (hold) |
| Dash / dodge roll | L (i-frames) |
| Sprint | Shift (hold) |
| Walk/Run toggle | Caps Lock |
| Interact | E |

Press into a wall while airborne to **wall-slide**; jump to wall-jump off it.

All bindings are registered at startup and can be rebound/persisted via the
Settings Kit.

## What's inside

- **Shared kits (submodules):** `core` (services), `settings_kit` (settings +
  rebinding), `inventory_kit` (items), `components_kit` (Health, StateMachine).
- **`platformer_controller_2d`:** a `CharacterBody2D` controller with a state
  machine and a **comprehensive animation controller** — idle, run, jump, fall,
  dodge-roll, a 3-hit attack combo, block, wall-slide, hurt and death — driving the
  14-animation **HeroKnight** character. Variable-height jump with coyote time +
  jump buffer, a `Camera2D` follower, and Health-driven hurt/death reactions.

## Credits

The demo character art is **"HeroKnight" by Sven Thole**
([sventhole.itch.io/hero-knight](https://sventhole.itch.io/hero-knight)) — free for
use in any game project, commercial or not (do not resell the raw asset). If you
ship a game with it, crediting Sven is appreciated. Swap it for your own art by
replacing `assets/heroknight/` and rebuilding the `SpriteFrames`.

## Modular mechanics

Exactly like the FPS controller — two ways to turn abilities off:

1. **Config flags** on `PlatformerConfig2D` → Inspector *Mechanics* group:
   `enable_sprint`, `enable_crouch`, `enable_walk_run_toggle`, `enable_dash`.
2. **Delete the state node** (`DashingState`, `CrouchingState`) from the player's
   `StateMachine`. Every transition into an optional state is gated by *flag AND
   state-present*, so either method disables it cleanly.

Core walking/running, jumping and falling are always on.

## Start your own game

This repo is a GitHub **template** — *Use this template*, clone with
`--recurse-submodules`, then:

1. Rename the project in `project.godot` and set your own icon.
2. Swap the character art: replace `addons/platformer_controller_2d/player/player_frames.tres`
   with your own `SpriteFrames` (idle / run / jump / fall).
3. Build levels under `src/levels/` using `addons/platformer_controller_2d/player/player.tscn`.
4. Tune feel on the `PlatformerConfig2D` resource.
5. Edit the rebindable action list in `src/globals/game_settings.gd`.

## Validate

```bash
godot --headless --path . --import
godot --headless --path . --script tests/test_platformer.gd   # expects RESULT: 0 failures
```

## License

MIT — see [LICENSE](LICENSE).

<!-- brand:end -->
---

<a href="https://sen.duckenclaw.eu"><img src=".github/duckclaw-icon.png" width="40" alt="DuckenClaw"></a>

Made by [DuckenClaw](https://sen.duckenclaw.eu), game developer and designer. More projects in my [portfolio](https://sen.duckenclaw.eu/portfolio).
<!-- /brand:end -->
