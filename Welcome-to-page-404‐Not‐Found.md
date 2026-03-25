# **Project 1: Tomb of Mask**

### Short Description
Tomb of the Mask is a fast‑paced arcade game where players navigate through procedurally generated vertical labyrinths. After finding a mysterious mask that grants the power to climb walls, you must use the **arrow keys** to dash through endless mazes, collect dots and coins, avoid deadly traps, and survive as long as possible. Simple keyboard controls hide deep strategic gameplay with two distinct modes: **Level Mode** and **Endless Mode**.

## Game Picture
<img width="512" height="724" alt="地图" src="https://github.com/user-attachments/assets/ab69410f-a2de-4a1f-a5d2-ded7d086a708" />

## Team Members
| Name | GitHub Account | Main Responsibilities |
| :--- | :--- | :--- |
| Yixiang Lu | Renshengwuqu | Programming, Game Mechanics Implementation, Audio Integration, Sound Effects Sourcing |
| Yan Wei Hao | yanweihao136699-art | Visual Asset Generation, UI/HUD Design, Sprite Creation |

<br>

## Index
- [General Analysis](#general-analysis)
  - [Genre](#genre)
  - [Similar Games](#similar-games)
  - [Game History](#game-history)

- [Design](#)
  - [Narrative Structure](#narrative-structure)
  - [Game Modes](#game-modes)
    - [Level Mode](#level-mode)
    - [Endless Mode](#endless-mode)
  - [Gameplay Mechanics](#gameplay-mechanics)
    - [Movement System](#movement-system)
    - [Coins Collection](#coins-collection)
    - [Power‑ups](#powerups)
    - [Enemies and Obstacles](#enemies-and-obstacles)
  - [Game Objects & Events](#game-objects-&-events)
  - [Controls](#controls)

- [UI](#ui)
  - [Menu Workflow](#menu-workflow)
  - [HUD Analysis](#hud-analysis)
  - [UI Sprite Sheet](#ui-sprite-sheet)

- [Audio](#audio)
  - [Music](#music)
  - [Sound Effects](#sound-effects)

- [Art](#art)
  - [Mood Analysis](#mood-analysis)
  - [Sprite Sheets](#sprite-sheets)
    - [Player Sprite](#player-sprite)
    - [Power‑up Sprites](#powerup-sprites)
  - [Level Art](#level-art)

- [References](#references)

---

<br>

# General Analysis

## Genre
- Arcade / Action / Endless Runner
- **PEGI Rating**: 7

## Similar Games
- **Tomb of Mask** – the inspired game
- **Pac‑Man** – maze navigation and dot collection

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

### Power‑ups
| Power‑up | Effect | Notes |
| :--- | :--- | :--- |
| **Shield** | Protects player from one enemy hit for 30 seconds | Activated by pressing **Spacebar** while shield is available |
| **Freeze** | Freezes the labyrinth and most enemies | Lava stops rising but still kills on contact; some enemies unaffected |

### Enemies and Obstacles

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
| | | Timer‑based actions | Move/shoot according to behavior pattern |
| **Environment** | Lava (Endless) | Timer increments | Lava level rises |
| | | Lava reaches player | Player death |
| | Exit Teleporter (Level Mode) | Player touches exit | Load next level |
| **Controller** | Game Manager | Level start/end | Spawn player, initialize objects |
| | | Player death | Deduct life, check continue/restart |

<br>

## Controls
- **Movement**: Press the **Arrow Keys** (↑, ↓, ←, →) to move in the corresponding direction.
  - The player will move in the chosen direction until hitting a wall or obstacle (inertia‑based movement, same as the original game).

---

<br>

# UI

## Menu Workflow

<img width="512" height="512" alt="WorkFlow" src="https://github.com/user-attachments/assets/b9b7bbc8-e4d1-4b19-989d-e7005b729a5c" />

## HUD Analysis
- **Top of Screen**: Current score, collected coins, level number
- **Bottom of Screen**: Active power‑up indicators with duration bars
- **During Gameplay**: Combo multiplier display, shield status (if active)
- **Endless Mode**: Lava level indicator showing how close lava is to player
- **Level Completion**: Star rating display (1–3 stars) showing performance

## UI Sprite Sheet
- Menu Settings
<img width="256" height="64" alt="UI11" src="https://github.com/user-attachments/assets/48b107a5-0dc2-4a5f-bdee-43a1e364ef1e" />

- In-Game Settings
<img width="64" height="64" alt="设置齿轮" src="https://github.com/user-attachments/assets/04a87ac4-1f74-4bc7-8998-595af146532d" />

- Back
<img width="128" height="64" alt="UI1" src="https://github.com/user-attachments/assets/f375ffc8-0beb-428d-a87b-1919d9196373" />


---

<br>

# Audio

## Music
| Track | Description | Scene | Source |
| :--- | :--- | :--- | :-- |
| [MenuSong.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/MenuSong.wav) / [MenuSong.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/MenuSong.ogg) | Symphonic metal with orchestral influence. | Main menu, mode select | [pixabay.com](https://pixabay.com/es/music/rock-symphonic-metal-01-436328/) - "Symphonic Metal 01" by **vjgalaxy** |
| [InGameSong.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/BattleSong.wav) / [InGameSong.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/Music/BattleSong.ogg) | Intense, driving loop with mechanical beats. | During gameplay | [pixabay.com](https://pixabay.com/es/music/rock-symphonic-metal-01-436328/) - "Brass fanfare with timpani and winchimes, reverberated" by **u_ss015dykrt** |
| [Win.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Win.wav) / [Win.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Win.ogg) | Short, triumphant brass. | Round win / match win screen | [pixabay.com](https://pixabay.com/es/sound-effects/musical-brass-fanfare-with-timpani-and-winchimes-reverberated-146260/) - "Brass fanfare with timpani and winchimes, reverberated" by **u_ss015dykrt** |

## Sound Effects
| Sound | Description | Trigger Event | Source |
| :--- | :--- | :--- | :-- |
| [Move.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Movement.wav) / [Move.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Movement.ogg) | Quick "whoosh" sound. | Player presses an arrow key to move | [pixabay.com](https://pixabay.com/es/sound-effects/pel%c3%adculas-y-efectos-especiales-8-bit-explosion1wav-14656/) - "Movement" by **freesound_community** |
| [CollectCoin.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Coins.wav) / [CollectCoin.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/Coins.ogg) | Slightly richer "ching". | Collecting a coin | [pixabay.com](https://pixabay.com/es/sound-effects/pel%c3%adculas-y-efectos-especiales-coin-recieved-230517/) - "coin recieved" by **RibhavAgrawal** |
| [PlayerDie.wav](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/PlayerDie.wav) / [PlayerDie.ogg](https://github.com/YanAnd-team/404-Not-Found/raw/refs/heads/main/Source/SFX/PlayerDie.ogg) | Dense explosion | Player collides with enemy | [pixabay.com](https://pixabay.com/es/sound-effects/pel%c3%adculas-y-efectos-especiales-8-bit-explosion1wav-14656/) - "8-bit Explosion1.wav" by **freesound_community** |


---

<br>

# Art

## Mood Analysis
The map adopts a pixel art style similar to Fireboy and Watergirl, but with richer details. The stone textures have a mossy green hue, presenting the weathered texture of ancient stone buildings, and the overall color tone is rather subdued. The characters, enemies, and items lean towards a classic 8-bit pixel style, with simple shapes and distinct outlines, giving it a retro game feel. The combination of these two styles allows the game to retain a sense of nostalgia while creating an atmosphere of exploring ancient ruins.

## Sprite Sheets

### Player Sprite
- Player
<img width="64" height="64" alt="忍者1下蹲" src="https://github.com/user-attachments/assets/f059bfd1-ba4a-4a5c-b548-33e6b30bfb99" />

### Power‑up Sprites
- Shield
<img width="64" height="64" alt="Shield" src="https://github.com/user-attachments/assets/64e07735-d598-44b4-a477-3333694f3196" />

- Freeze
<img width="64" height="64" alt="Ice" src="https://github.com/user-attachments/assets/914e38fb-5822-42d7-a8b2-f608701c3c14" />

## Level Art
- Wall1
<img width="64" height="64" alt="方块1" src="https://github.com/user-attachments/assets/1d2214de-80bd-4c9b-9afd-71036e775811" />

- Wall2
<img width="64" height="64" alt="方块2" src="https://github.com/user-attachments/assets/e95c9e0b-503a-4a30-8c1a-c8bb8b54c895" />

- Wall3
<img width="64" height="64" alt="方块3" src="https://github.com/user-attachments/assets/0bcb84ab-15e8-4f5d-92f5-1a9685f2fad6" />

- Hiden Spikes
<img width="213" height="64" alt="尖刺陷阱待发状态" src="https://github.com/user-attachments/assets/bcf88aaf-84e1-4992-8f34-48c79029ab59" />

---

<br>

# References
- Wikipedia. Tomb of the Mask: https://fr.wikipedia.org/wiki/Tomb_of_the_Mask 
- Game Developer. Tomb of the Mask: Enemy Analysis: https://www.gamedeveloper.com/design/tomb-of-the-mask-enemy-analysis  
- Metacritic. Tomb of the Mask Reviews: https://www.metacritic.com/game/tomb-of-the-mask/  
- Northwestern University. Tomb of the Mask Blog Post: https://sites.northwestern.edu/mariamalkhulaifi/tomb-of-the-mask/  

