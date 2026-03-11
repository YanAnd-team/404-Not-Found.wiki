# **Project 1: Tank Trouble**

### Short Description
Tank Trouble is a fast‑paced arcade top‑down shooter where players command battle tanks inside destructible labyrinth arenas. Bullets ricochet off walls, power‑ups spawn randomly, and the environment evolves as walls are destroyed. Compete locally with up to four players in PvPvE or team battles. Simple controls hide deep strategic possibilities—master the ricochet, control power‑ups, and dominate the arena.

## Game Picture

## Team Members
| Name | GitHub Account | Main Responsibilities |
| :--- | :--- | :--- |
| Yixiang Lu| Renshengwuqu | Programming, Game Mechanics Implementation, Audio Integration, Sound Effects Sourcing |
| Yan Wei Hao | yanweihao136699-art | Visual Asset Generation, UI/HUD Design, Sprite Creation |

## Index
1. [General Analysis](#general-analysis)
    * [Genre](#genre)
    * [Similar Games](#similar-games)
    * [Game History](#game-history)
2. [Design](#design)
    * [Narrative Structure](#narrative-structure)
    * [Arena Design](#arena-design)
    * [Gameplay Mechanics](#gameplay-mechanics)
      * [Core Rules](#core-rules)
      * [Power‑ups](#powerups)
      * [Game Objects & Events](#game-objects--events)
    * [Controls](#controls)
3. [UI](#ui)
    * [Menu Workflow](#menu-workflow)
    * [HUD Analysis](#hud-analysis)
    * [UI Sprite Sheet](#ui-sprite-sheet)
4. [Audio](#audio)
    * [Music](#music)
    * [Sound Effects](#sound-effects)
5. [Art](#art)
    * [Mood Analysis](#mood-analysis)
    * [Sprite Sheets](#sprite-sheets)
      * [Tank Sprites](#1-tank-sprites)
      * [Power‑up Sprites](#2-powerup-sprites)
      * [UI Elements](#3-ui-elements)
    * [Level Art](#level-art)
6. [References](#references)

---

<br>

# General Analysis

## Genre
- Arcade / Top‑Down Shooter / Competitive Multiplayer
- **PEGI Rating**: 7 (non‑realistic tank combat, no blood or explicit violence)

## Similar Games
- **Original Tank Trouble** (browser game) – the direct inspiration.
- **Battle City** – classic tank shooter with maze levels.

## Game History
- **Original Creators**: The original *Tank Trouble* was created by Danish developer **Mads Purup** and released in **December 2007** as a Flash browser game. It became a worldwide hit on platforms like Y8 due to its simple yet addictive ricochet‑based combat.
- **Evolution**: Over the years, fan versions and sequels, such as Tank Trouble 2, have added new weapons and multiplayer modes. **Tank Trouble: Steel Arena** is a reimagining that expands the concept with destructible environments, local support for up to four players, team modes, and procedurally generated arenas, all while keeping the core ricochet mechanic intact.

---

<br>

# Design

## Narrative Structure
The game has no elaborate story. Players are tank commanders competing in a military training simulation called the *Steel Arena*. The arenas are procedurally generated labyrinths designed to test combat skills. The only two “characters” are the AI‑controlled opponent (in single‑player) or the other human players. Victory is determined by skill and adaptability.

## Arena Design
Maps are **procedurally generated** each match, ensuring no two games play the same. Generation parameters include:
- **Maze complexity** (open areas vs. narrow corridors).
- **Wall density** and initial destructibility.
- **Spawn points** for players and power‑ups.

**Arena Features:**
- **Walls** have health points. They can be destroyed after sustaining enough bullet hits, changing the battlefield layout dynamically.
- **Random power‑up spawns** appear at regular intervals in unoccupied cells.
- The arena is enclosed; bullets bounce indefinitely until they time out.

## Gameplay Mechanics

### Core Rules
1.  **Movement**: Tanks use **hull steering**. Left/right rotates the hull; up/down moves forward/backward in the direction the cannon points. This realistic control scheme adds depth.
2.  **Combat**: Firing a bullet that ricochets off walls. Bullets disappear after a set time/distance. A tank is destroyed if hit by any bullet (including its own after a rebound).
3.  **Destructible Environment**: Each wall segment has health. When reduced to zero, the wall is removed, opening new paths.
4.  **Power‑ups**: Randomly spawn. Picking one grants a temporary advantage (see below).
5.  **Collision**:
    - Tanks cannot pass through walls.
    - Friendly fire is **always on** – a bullet can hit any tank, including the shooter after a rebound.
6.  **Round System**: Matches are played in rounds. The first player/team to win a set number of rounds (e.g., best of 5) wins the match.

### Power‑ups
| Power‑up | Effect | Duration |
| :--- | :--- | :--- |
| **Rapid Fire** | Increased firing rate | 10 seconds |
| **Shield** | Rebound bullets | 15 seconds |
| **Speed Boost** | Increased movement speed | 10 seconds |
| **Shotgun** | Fires 5 bullets in a spread | 10 shots |
| **Explosive** | Increases bullets damage range | 10 shots |

### Game Objects & Events

| Category | Object | Events | Actions |
| :--- | :--- | :--- | :--- |
| **Player** | Tank (controllable) | Key press (move/rotate) | Update position/rotation, play movement sound |
| | | Fire key pressed | Create bullet at cannon position, play shot sound |
| **Non‑Player** | AI Tank (single‑player) | Update per frame | Pathfind, aim, fire based on AI logic |
| **Arena** | Wall | Bullet collides | Reduce wall health; if health ≤0, remove wall and play destruction effect; else bounce bullet |
| **Items** | Power‑up spawner | Timer elapsed | Spawn random power‑up at random empty location |
| | Power‑up pickup | Tank touches power‑up | Apply effect to tank, despawn power‑up |
| **Controller** | Game Manager | Round start/end | Manage score, respawn tanks, reset arena |
| | Round Manager | Tank destroyed | Increase opponent score, check win condition, start next round if needed |

## Controls
- **Player 1**:
    - Move: **W / S** (forward/backward), **A / D** (rotate left/right)
    - Fire: **Q**
- **Player 2**:
    - Move: **Arrow Keys ↑/↓** (forward/backward), **←/→** (rotate)
    - Fire: **SPACE**
- **Player 3**:
    - Move: **I / K** (forward/backward), **J / L** (rotate)
    - Fire: **H**
- **Player 4**:
    - Move and Rotate: MOUSE
    - Fire: **LEFT CLICK**
- **Pause / Menu**: **5**

---

<br>

# UI

## Menu Workflow

<img width="512" height="512" alt="WorkFlow" src="https://github.com/user-attachments/assets/2da849e7-0477-442a-b9b1-18b406404007" />

## HUD Analysis
- **Top‑Center**: Current round number, match score (e.g., 2–1).
- **Power‑up Indicator**: When a player picks up a power‑up, an icon appears near their tank or in their status area with a duration bar.

## UI Sprite Sheet
`[Image: UI_SpriteSheet.png]` – must contain:
- Buttons: Start, Single Player, Multiplayer, Settings, Back, Next Round, etc.
- Icons: Tank silhouettes (blue, red, green, yellow), power‑up icons (rapid fire, multi‑shot, shield, speed).
- Status elements: Heart (life), bullet icon, timer bar.
- Popup frames: Pause menu, round result panel.

---

<br>

# Audio

## Music
| Track | Description | Scene | Source |
| :--- | :--- | :--- | :-- |
| [MenuSong.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/MenuSong.wav) / [MenuSong.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/MenuSong.ogg) | Symphonic metal with orchestral influence. | Main menu, mode select | [pixabay.com](https://pixabay.com/es/music/rock-symphonic-metal-01-436328/) - "Symphonic Metal 01" by **vjgalaxy** |
| [BattleSong.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/BattleSong.wav) / [BattleSong.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/BattleSong.ogg) | Intense, driving loop with mechanical beats. | During gameplay | [pixabay.com](https://pixabay.com/es/music/rock-symphonic-metal-01-436328/) - "Brass fanfare with timpani and winchimes, reverberated" by **u_ss015dykrt** |
| [Win.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Win.wav) / [Win.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Win.ogg) | Short, triumphant brass. | Round win / match win screen | [Pixabay](https://pixabay.com/es/sound-effects/musical-brass-fanfare-with-timpani-and-winchimes-reverberated-146260/) - "Brass fanfare with timpani and winchimes, reverberated" by **u_ss015dykrt** |

## Sound Effects
| Sound | Description | Trigger Event | Source |
| :--- | :--- | :--- | :-- |
| [TankMove.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/TankMove.wav) / [TankMove.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/TankMove.ogg) | Continuous tread rumble. | While moving forward/backward | [mixkit.co](https://mixkit.co/free-sound-effects/tanks/) - "Very old war tank" |
| [TankShot.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/TankShot.wav) / [TankShot.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/TankShot.ogg) | Deep “thump”. | Standard bullet fired | [soundbible.com](https://soundbible.com/909-Cannon.html) - "Cannon" by **nps.gov** |
| [WallBreak.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/WallBreak.wav) / [WallBreak.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/WallBreak.ogg) | A mini-explosion. | Wall destroyed | [pixabay.com](https://pixabay.com/es/sound-effects/horror-explosion-with-debris-494320/) - "Explosion with Debris" by **DRAGON-STUDIO** |
| [TankDie.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/TankDie.wav) / [TankDie.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/TankDie.ogg) | Medium explosion. | Tank destroyed | [soundbible.com](https://soundbible.com/2075-RPG-Plus-Shrapnel.html) - "RPG Plus Shrapnel" by **Mike Koenig** |

---

<br>

# Art

## Mood Analysis
- **Art Style**: Minimalist / Vector‑inspired / Neon‑accented. Retains the clean lines of the original Flash game but with modern touches.
- **Color Palette**: Dark backgrounds (dark grey/black) to make tanks and power‑ups pop. Walls are light grey with subtle grid lines. Tanks are brightly colored (blue, red, green, yellow) for easy identification. Power‑ups glow with vibrant colors (yellow for speed, cyan for shield, etc.).
- **Tone**: Competitive, energetic, slightly cartoonish – no gore, just fun arcade action.

## Sprite Sheets

### 1. Tank Sprites
`Tank_Sprites.png` (e.g., 512x512)
- **Rows**: One per player color (Blue, Red, Green, Yellow).
- **Columns**: 4 frames – cannon up (default), cannon right, cannon down, cannon left (rotation animation).
- **Additional row**: Explosion animation (4–8 frames).

### 2. Power‑up Sprites
`Powerup_Sprites.png` (e.g., 256x128)
- Icons for each power‑up: Rapid Fire (three bullets), Multi‑shot (three small circles), Shield (bubble), Speed (lightning bolt). Also include a generic “?” for random spawn indicator.

### 3. UI Elements
`UI_Sprites.png` (as described in UI section).

## Level Art
`Arena_Tileset.png` (e.g., 512x512)
- **Wall tiles**: 64x64 pixel square with metallic texture and rivets. Include undamaged, damaged (cracked), and almost‑destroyed variants if animated destruction is desired.
- **Floor tiles**: Dark grey grid pattern.
- **Spawn point markers**: Optional small “1”, “2”, etc., on the floor.
- **Destructible wall indicator**: Maybe a slight overlay to show health.


---

<br>

# References
- Original Tank Trouble (Flash game, 2007) – Mads Purup & Mads Beier.
- Tank Trouble 2 – expanded weapons and modes.
- Student project examples (as provided in assignment):
  - [https://github.com/RedPillStudios/Last-Resort-Project/wiki](https://github.com/RedPillStudios/Last-Resort-Project/wiki)
  - [https://github.com/nicobabot/OutZone_AlchemistStudio/wiki](https://github.com/nicobabot/OutZone_AlchemistStudio/wiki)
  - [https://github.com/lFreecsc/Gunbird/wiki](https://github.com/lFreecsc/Gunbird/wiki)
