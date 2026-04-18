# Bullet Hell Game

A 2D bullet hell arcade game written in C++ using the SDL2 library. The player navigates a large scrolling arena, dodges waves of enemy projectiles, and defeats enemies across multiple stages.

## Tech Stack

| Component | Details |
|-----------|---------|
| **Language** | C++ (C++11 or later) |
| **Graphics / Input** | [SDL2 2.0.10](https://www.libsdl.org/) |
| **Build (Windows)** | Visual Studio 2019 solution (`.sln` / `.vcxproj`) |
| **Build (Linux/GCC)** | Single GCC command (see below) |
| **Asset format** | BMP bitmaps (`bmp/` directory) |

## Architecture

The entire game lives in a single source file: **`main.cpp`**.  
It is structured around two central structs and a flat set of functions:

```
engine          – window, renderer, textures, camera, score, timers, global state
character       – position, velocity, HP, bullets array, attack patterns (used for both player and enemies)
bullet          – position, velocity, size, direction
attackPattern   – bullet velocity vectors, count, speed, fire delay
timer           – delta time, FPS counter, world time, shoot/invincibility timers
```

### Game Loop (60 FPS target)

```
countTime → checkInput → movePlayer / moveEnemy
         → shootPlayer / shootEnemy
         → specialAttackHighlight / specialAttackMega
         → handleBullets (collision detection)
         → placeHeart (health pickup)
         → renderFrame
         → changeLevel (stage progression)
```

### Key Systems

- **Camera** – follows the player and is clamped to the 4000 × 2000 pixel world.
- **Collision** – AABB (axis-aligned bounding box) checks between bullets and characters.
- **Attack patterns** – enemies have two configurable `attackPattern` slots; the boss enemy alternates between a regular spread attack and a special bullet pattern.
- **Special attacks (player)**:
  - *Highlight* – area effect special move.
  - *Mega bullet* – large slow projectile that clears the screen.
- **Scoring** – consecutive hits multiply the score bonus (`×1.1` per hit); getting hit resets the multiplier and deducts a point.
- **Stages** – 3 stages with different backgrounds (`level1–3.bmp`) and enemy types. Stage 3 introduces a boss enemy with a second attack pattern.

## Project Structure

```
BulletHellGame/
├── main.cpp                  # All game logic and rendering
├── bmp/                      # BMP sprite assets
│   ├── playerU/D/L/R/...bmp  # Player directional sprites (8 directions)
│   ├── enemy1/2/3.bmp        # Enemy sprites
│   ├── projectile*.bmp       # Player bullet sprites
│   ├── fireball.bmp          # Enemy bullet sprite
│   ├── megaBullet.bmp        # Special attack bullet
│   ├── level1/2/3.bmp        # Stage backgrounds
│   ├── repair.bmp            # Health pickup
│   ├── highlight/2.bmp       # Special attack effects
│   ├── boom.bmp              # Score display background
│   └── cs8x8.bmp             # 8×8 bitmap font charset
├── SDL2-2.0.10/              # Bundled SDL2 library (headers + prebuilt libs)
├── comp                      # GCC build command (Linux)
├── szablon2vs19.sln          # Visual Studio 2019 solution
└── szablon2vs19.vcxproj      # Visual Studio project file
```

## Building & Running

### Windows — Visual Studio

1. Open `szablon2vs19.sln` in Visual Studio 2019 or later.
2. Select the desired configuration (`Debug` or `Release`) and platform (`Win32` or `x64`).
3. Build and run — the SDL2 DLL must be alongside the executable (the project links against the bundled `SDL2-2.0.10/lib/` libraries).

### Linux — GCC

```bash
g++ -O2 -I./SDL2-2.0.10/include -L. -o main main.cpp -lm -lSDL2 -lpthread -ldl -lrt
./main
```

> **Note:** You need SDL2 installed on the system (`libsdl2-dev` on Debian/Ubuntu) or ensure `libSDL2.a` is present in the project root (it is included in the repository).

## Controls

| Key | Action |
|-----|--------|
| **Arrow keys** | Move the player (8-directional) |
| **W / A / S / D** | Shoot Up / Left / Down / Right |
| **Space** | Special attack – Highlight |
| **B** | Special attack – Mega bullet |
| **N** | Start a new game |
| **Esc** | Quit |

## Gameplay

- **Objective:** Defeat the enemy in each of the 3 stages.
- **HP:** Player starts with 10 HP; each hit by an enemy bullet costs 1 HP. After taking damage the player is invincible for 3 seconds.
- **Health pickups:** A repair item (`repair.bmp`) spawns on the arena; walk over it to gain 1 HP.
- **Scoring:** Each hit on the enemy adds `1 × scoreBonus`; the bonus multiplies by 1.1 per consecutive hit and resets to 1 when the player is hit.
- **Stage clear:** Defeat the enemy to advance. Score is displayed on stage completion.
- **Game over / Restart:** Press **N** at any time to restart from Stage 1.
