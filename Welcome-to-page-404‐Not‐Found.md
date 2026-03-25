# **Project 1: Tomb of Mask**

### Short Description
Tomb of the Mask is a fast‑paced arcade game where players navigate through procedurally generated vertical labyrinths. After finding a mysterious mask that grants the power to climb walls, you must use the **arrow keys** to dash through endless mazes, collect dots and coins, avoid deadly traps, and survive as long as possible. Simple keyboard controls hide deep strategic gameplay with two distinct modes: **Level Mode** and **Endless Mode**.

## Game Picture



## Team Members
| Name | GitHub Account | Main Responsibilities |
| :--- | :--- | :--- |
| Yixiang Lu | Renshengwuqu | Programming, Game Mechanics Implementation, Audio Integration, Sound Effects Sourcing |
| Yan Wei Hao | yanweihao136699-art | Visual Asset Generation, UI/HUD Design, Sprite Creation |
| Enzo |  |  |

## Index

---

<br>

# General Analysis

## Genre
- Arcade / Action / Endless Runner
- **PEGI Rating**: 7

## Similar Games
- **Original Tank Trouble** (browser game) – the direct inspiration.
- **Battle City** – classic tank shooter with maze levels.

## Game History
- **Original Creators**: Tomb of the Mask was developed by **Happymagenta** (a small team led by developer Shelzy and a group of artists) and published by **Playgendary**.
- **Release Date**: First released on **February 9, 2016** for iOS, followed by Android in September 2016.
- **Platforms**: iOS, Android, Nintendo Switch. The PC version presented here is a faithful adaptation using keyboard controls.
- **Success**: The game has been downloaded over 900 million times and generated over $200 million in revenue as of 2021.
- **Legacy**: Known for its polished controls, retro pixel art style, and addictive arcade gameplay. The game features both a **Level Mode** and **Endless Mode**.

---

<br>

# Design

## Narrative Structure
The player character enters a mysterious tomb and discovers a strange mask. Upon wearing it, they gain the extraordinary ability to **climb walls** with ease and speed. This marks the beginning of an endless adventure through procedurally generated vertical labyrinths. The game has no complex storyline—the focus is purely on fast reflexes, survival, and achieving high scores.

## Game Modes

### Level Mode
- **Structure**: Level‑based progression.
- **Objective**: Collect all dots and stars in each level, then find the exit teleporter to advance.
- **Star Rating**: Each level has a 3‑star rating system based on performance.
- **Difficulty**: New enemies and traps are introduced gradually, with simple tutorials for each new mechanic.

### Endless Mode
- **Structure**: Infinite procedurally generated vertical labyrinth.
- **Mechanic**: Lava rises from the bottom of the screen, forcing the player to constantly move upward.
- **Objective**: Survive as long as possible while collecting coins. The game ends when lava touches the player.

## Gameplay Mechanics

### Movement System
- **Control**: Press one of the **arrow keys** (↑, ↓, ←, →) to move in that direction.
- **Inertia**: The character has momentum and cannot change direction until hitting a wall or obstacle.
- **Wall Climbing**: After obtaining the mask, the character can stick to and scale walls freely.

### Coins Collection
- Coins are the in‑game currency and points used to purchase masks, power‑ups, and upgrades.
- Points contribute to score and, in Level Mode, unlock shields at level completion.

### Power‑ups (Endless Mode)
| Power‑up | Effect | Notes |
| :--- | :--- | :--- |
| **Shield** | Protects player from one enemy hit for 30 seconds | Activated by pressing **Spacebar** while shield is available |
| **Freeze** | Freezes the labyrinth and most enemies | Lava stops rising but still kills on contact; some enemies unaffected |
| **Magnet** | Attracts nearby points and coins to the player | — |
| **Score Booster** | Adds 5 to the score multiplier | — |

### Enemies and Obstacles
The game features 10 distinct enemies, each with unique behavior:

| Enemy | Behavior | Notes |
| :--- | :--- | :--- |
| **Spikes** | Kill on contact | Basic hazard |
| **Hidden Spikes** | Extend spikes only after player steps on them | Requires quick movement |
| **Lava** | Rises gradually; kills on contact | Main threat in Endless Mode |
| **Ghost** | Moves horizontally or vertically in fixed patterns | — |
| **Gun Trap** | Shoots deadly arrows in one direction | — |
| **Puffer Fish** | Inflates and becomes deadly on contact | Harmless when inactive |
| **Circular Saw** | Pursues player once activated | — |

## Game Objects & Events

| Category | Object | Events | Actions |
| :--- | :--- | :--- | :--- |
| **Player** | Masked Character | Arrow key pressed | Move in chosen direction until hitting wall |
| | | Spacebar pressed (shield equipped) | Activate shield protection |
| | | Collision with enemy | Trigger death animation, lose life |
| **Collectibles** | Coins | Player touches coin | Add to coin total increase score by 1 |
| | Stars | Player touches star | Add to level star collection |
| **Power‑ups** | Power‑up icon | Player touches power‑up | Apply temporary effect |
| **Enemies** | Various (7 types) | Collision with player | Player death |
| | | Timer‑based and triggered actions | Move/shoot according to behavior pattern |
| **Environment** | Lava (Endless) | Timer increments | Lava level rises |
| | | Lava reaches player | Player death |
| | Exit Teleporter (Level Mode) | Player touches exit | Load next level |
| **Controller** | Game Manager | Level start/end | Spawn player, initialize objects |
| | | Player death | Deduct life, check continue/restart |

## Controls
- **Movement**: Press the **Arrow Keys** (↑, ↓, ←, →) to move in the corresponding direction.
  - The player will move in the chosen direction until hitting a wall or obstacle (inertia‑based movement, same as the original game).

---

<br>

# UI

## Menu Workflow

<img width="512" height="512" alt="WorkFlow" src="https://github.com/user-attachments/assets/2da849e7-0477-442a-b9b1-18b406404007" />

## HUD Analysis
- **Top‑Center**: Current round number.
- **Bottom-Center**: Each Player's match score (e.g., 2–1)
- **Power‑up Indicator**: When a player picks up a power‑up, an icon appears near their tank or in their status area with a duration bar.

## UI Sprite Sheet
- Start
<img width="256" height="16" alt="UI1" src="https://github.com/user-attachments/assets/64855ef5-9e27-442d-a1cf-c7499a85fd66" /> 

- Menu Settings
<img width="256" height="16" alt="UI2" src="https://github.com/user-attachments/assets/84476d18-6147-49f8-b77c-ccc4fae5a83d" /> 

- In-Game Settings
<img width="64" height="64" alt="Setting" src="https://github.com/user-attachments/assets/2d49db34-09e9-471b-bc92-de7e560549d8" />

- Single Player
<img width="256" height="16" alt="UI4" src="https://github.com/user-attachments/assets/1f2989a6-dcbc-4ff3-9f96-b4e18790f527" />

- Multiplayer
<img width="256" height="20" alt="UI12" src="https://github.com/user-attachments/assets/c1fd588c-1a20-4351-b1c3-19b91712fe2f" />

- Back
<img width="256" height="27" alt="UI13" src="https://github.com/user-attachments/assets/109d1529-f7f8-4d1f-84ed-9f53b247314c" />



---

<br>

# Audio

## Music
| Track | Description | Scene | Source |
| :--- | :--- | :--- | :-- |
| [MenuSong.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/MenuSong.wav) / [MenuSong.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/MenuSong.ogg) | Symphonic metal with orchestral influence. | Main menu, mode select | [pixabay.com](https://pixabay.com/es/music/rock-symphonic-metal-01-436328/) - "Symphonic Metal 01" by **vjgalaxy** |
| [BattleSong.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/BattleSong.wav) / [BattleSong.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/BattleSong.ogg) | Intense, driving loop with mechanical beats. | During gameplay | [pixabay.com](https://pixabay.com/es/music/rock-symphonic-metal-01-436328/) - "Brass fanfare with timpani and winchimes, reverberated" by **u_ss015dykrt** |
| [Win.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Win.wav) / [Win.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Win.ogg) | Short, triumphant brass. | Round win / match win screen | [pixabay.com](https://pixabay.com/es/sound-effects/musical-brass-fanfare-with-timpani-and-winchimes-reverberated-146260/) - "Brass fanfare with timpani and winchimes, reverberated" by **u_ss015dykrt** |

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
The art style combines industrial steel aesthetics with pixel art. The environment (walls, floors) uses a grayish, muted palette to emphasize a cold, metallic arena. Tanks and power‑ups feature brighter colors for contrast and readability. Power‑up icons are designed with a smooth outer circle and pixel‑art interior. 

## Sprite Sheets

### 1. Tank Sprites
* <img width="128" height="128" alt="Tank3" src="https://github.com/user-attachments/assets/ca341c81-4af4-4edb-bd9f-8f2c3ee5301c" />

<br>

* <img width="128" height="128" alt="Tank6" src="https://github.com/user-attachments/assets/f61fb712-0070-4f8b-9137-5836862aad22" />

<br>

* <img width="128" height="128" alt="Tank5" src="https://github.com/user-attachments/assets/c0b12a54-0ebe-4832-998f-5924d31f182c" />

### 2. Power‑up Sprites
- Rapid Fire
<img width="128" height="128" alt="Rapid Fire" src="https://github.com/user-attachments/assets/908c1f32-b0c7-4b79-8973-10d526eaeaa0" />

- Shield
<img width="128" height="128" alt="Shield" src="https://github.com/user-attachments/assets/64e07735-d598-44b4-a477-3333694f3196" />

- Speed Boost
<img width="128" height="128" alt="Speed Boost" src="https://github.com/user-attachments/assets/777208c4-4795-4929-a041-1e8664cae5e3" />

- Shotgun
<img width="128" height="128" alt="Shotgun" src="https://github.com/user-attachments/assets/b3955453-9671-4a89-838b-b75dcef0c6f2" />

- Explosive
<img width="128" height="128" alt="Explosive" src="https://github.com/user-attachments/assets/7773b1b4-033a-48df-b3c0-9e9b592213fb" /> 

- Ghost Shell
<img width="128" height="128" alt="Ghost Shell" src="https://github.com/user-attachments/assets/0a8bb103-12b7-4a04-a27f-4ed2133a3b01" />

## Level Art
- Normal Wall
<img width="64" height="64" alt="Block2" src="https://github.com/user-attachments/assets/b4b1751c-e5a2-416d-828a-b26d64615176" />

- Reinforced Wall
<img width="64" height="64" alt="Block3" src="https://github.com/user-attachments/assets/d20caa17-7aff-4218-9d46-15a7202437d9" />

---

<br>

# References
- Original Tank Trouble (Flash game, 2007) – Mads Purup & Mads Beier.
- History of Tank Trouble: https://tanktrouble-tank-game.fandom.com/wiki/TankTrouble
