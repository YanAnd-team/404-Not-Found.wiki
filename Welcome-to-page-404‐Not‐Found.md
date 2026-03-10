# **Project 1: Tank Trouble**

### Short Description
Tank Trouble is a fast‑paced arcade top‑down shooter where players command battle tanks inside destructible labyrinth arenas. Bullets ricochet off walls, power‑ups spawn randomly, and the environment evolves as walls are destroyed. Compete locally with up to four players in PvPvE or team battles. Simple controls hide deep strategic possibilities—master the ricochet, control power‑ups, and dominate the arena.

## Game Picture

## Team Members
| Name | GitHub Account | Main Responsibilities |
| :--- | :--- | :--- |
| Yixiang Lu| Renshengwuqu | Programmer |
| Yan Wei Hao | yanweihao136699-art | Art Designer, UI Creation, SFX |

---

<br>

# General Analysis

## Genre
- Arcade / Top‑Down Shooter / Competitive Multiplayer
- **PEGI Rating**: 7 (non‑realistic tank combat, no blood or explicit violence)

## Similar Games
- **Original Tank Trouble** (browser game) – the direct inspiration.
- **Battle City** – classic tank shooter with maze levels.
- **Worms** – projectile ricochet and turn‑based strategy.
- **Super Smash Bros.** (arena‑style combat with power‑ups).

## Game History
- **Original Creators**: The original *Tank Trouble* was created by Danish developers **Mads Purup** and **Mads Beier** and released in **December 2007** as a Flash browser game. It became a worldwide hit on platforms like 4399 due to its simple yet addictive ricochet‑based combat.
- **Evolution**: Over the years, fan versions and sequels (Tank Trouble 2) added new weapons and multiplayer modes. **Tank Trouble** is a modern reimagining that expands the concept with destructible environments, local multiplayer for up to four players, team modes, and procedurally generated arenas, while keeping the core ricochet mechanic intact.

---

<br>

# Design

## Narrative Structure
The game has no elaborate story. Players are tank commanders competing in a military training simulation called the *Steel Arena*. The arenas are procedurally generated labyrinths designed to test combat skills. The only two “characters” are the AI‑controlled opponent (in single‑player) or the other human players. Victory is determined by skill and adaptability.

## Arena Design (instead of fixed levels)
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
    - If two tanks collide, the **slower one is destroyed** (based on momentum).
    - Friendly fire is **always on** – a bullet can hit any tank, including the shooter after a rebound.
6.  **Round System**: Matches are played in rounds. The first player/team to win a set number of rounds (e.g., best of 5) wins the match.

### Power‑ups
| Power‑up | Effect | Duration |
| :--- | :--- | :--- |
| **Rapid Fire** | Increased firing rate. | 8 seconds |
| **Multi‑shot** | Fires three bullets in a spread. | Next 3 shots |
| **Shield** | Absorbs one hit. | Until used |
| **Speed Boost** | Increased movement speed. | 8 seconds |
| *Additional (optional)*: Laser (pierces walls), Homing Missile, etc. | | |

### Game Objects & Events

| Category | Object | Events | Actions |
| :--- | :--- | :--- | :--- |
| **Player** | Tank (controllable) | Key press (move/rotate) | Update position/rotation, play movement sound |
| | | Fire key pressed | Create bullet at cannon position, play shot sound |
| **Non‑Player** | AI Tank (single‑player) | Update per frame | Pathfind, aim, fire based on AI logic |
| **Arena** | Wall | Bullet collides | Reduce wall health; if health ≤0, remove wall and play destruction effect; else bounce bullet |
| | Boundary | Tank/bullet leaves arena | Prevent movement / destroy bullet |
| **Items** | Power‑up spawner | Timer elapsed | Spawn random power‑up at random empty location |
| | Power‑up pickup | Tank touches power‑up | Apply effect to tank, play pickup sound, despawn power‑up |
| **Controller** | Game Manager | Round start/end | Manage score, respawn tanks, reset arena |
| | Round Manager | Tank destroyed | Increase opponent score, check win condition, start next round if needed |

## Controls
- **Player 1 (Blue)**:
    - Move: **W / S** (forward/backward), **A / D** (rotate left/right)
    - Fire: **G** (or **Q**, depending on version)
- **Player 2 (Red)**:
    - Move: **Arrow Keys ↑/↓** (forward/backward), **←/→** (rotate)
    - Fire: **M** (or **/**)
- **Player 3 (Green)**:
    - Move: **T / G** (forward/backward), **F / H** (rotate)
    - Fire: **R** (customizable)
- **Player 4 (Yellow)**:
    - Move: **I / K** (forward/backward), **J / L** (rotate)
    - Fire: **U** (customizable)
- **Pause / Menu**: **Escape**

*Note: Controls can be remapped in the settings menu.*

---

<br>

# UI

## Menu Workflow

<img width="720" height="680" alt="WorkFlow" src="https://github.com/user-attachments/assets/2da849e7-0477-442a-b9b1-18b406404007" />

## HUD Analysis
- **Top‑Left**: Player 1 status (tank icon, health/remaining lives, active power‑up icon).
- **Top‑Right**: Player 2/3/4 status (similar).
- **Bottom‑Center**: Current round number, match score (e.g., 2–1), and timer until next power‑up spawn.
- **Center‑Screen (temporary)**: Kill feed messages (“Player 1 eliminated Player 2”).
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
| Track | Description | Scene |
| :--- | :--- | :--- |
| `MenuTheme.wav/ogg` | Upbeat, electronic – sets the arcade tone. | Main menu, mode select |
| `BattleTheme.wav/ogg` | Intense, driving loop with mechanical beats. | During gameplay |
| `VictoryFanfare.wav/ogg` | Short, triumphant brass. | Round win / match win screen |
| `DefeatSting.wav/ogg` | Somber but short. | Round loss / match loss |

## Sound Effects (FX)
| Sound | Description | Trigger Event |
| :--- | :--- | :--- |
| `TankMove.wav/ogg` | Continuous tread rumble. | While moving forward/backward |
| `TankRotate.wav/ogg` | Gear grind. | When rotating hull |
| `CannonFire.wav/ogg` | Deep “thump”. | Standard bullet fired |
| `Ricochet.wav/ogg` | Sharp metallic ping. | Bullet hits a wall |
| `WallBreak.wav/ogg` | Crumbling concrete. | Wall destroyed |
| `Explosion.wav/ogg` | Medium explosion. | Tank destroyed |
| `PowerUpPickup.wav/ogg` | Bright “ding”. | Tank collects power‑up |
| `PowerUpSpawn.wav/ogg` | Ethereal hum. | Power‑up appears |
| `UIClick.wav/ogg` | Soft click. | Any menu button press |
| `CountdownBeep.wav/ogg` | Beep. | Round start countdown |

*All audio files must be provided in both **WAV** and **OGG** formats.*

---

<br>

# Art

## Mood Analysis
- **Art Style**: Minimalist / Vector‑inspired / Neon‑accented. Retains the clean lines of the original Flash game but with modern touches.
- **Color Palette**: Dark backgrounds (dark grey/black) to make tanks and power‑ups pop. Walls are light grey with subtle grid lines. Tanks are brightly colored (blue, red, green, yellow) for easy identification. Power‑ups glow with vibrant colors (yellow for speed, cyan for shield, etc.).
- **Tone**: Competitive, energetic, slightly cartoonish – no gore, just fun arcade action.

## Sprite Sheets (PNG with transparency, power‑of‑two resolutions)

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

## Level Art (Tileset)
`Arena_Tileset.png` (e.g., 512x512)
- **Wall tiles**: 64x64 pixel square with metallic texture and rivets. Include undamaged, damaged (cracked), and almost‑destroyed variants if animated destruction is desired.
- **Floor tiles**: Dark grey grid pattern.
- **Spawn point markers**: Optional small “1”, “2”, etc., on the floor.
- **Destructible wall indicator**: Maybe a slight overlay to show health.

*All images must use power‑of‑two dimensions (e.g., 256x256, 512x128).*

---

<br>

# References
- Original Tank Trouble (Flash game, 2007) – Mads Purup & Mads Beier.
- Tank Trouble 2 – expanded weapons and modes.
- Student project examples (as provided in assignment):
  - [https://github.com/RedPillStudios/Last-Resort-Project/wiki](https://github.com/RedPillStudios/Last-Resort-Project/wiki)
  - [https://github.com/nicobabot/OutZone_AlchemistStudio/wiki](https://github.com/nicobabot/OutZone_AlchemistStudio/wiki)
  - [https://github.com/lFreecsc/Gunbird/wiki](https://github.com/lFreecsc/Gunbird/wiki)
