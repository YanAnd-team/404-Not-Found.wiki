# Welcome to page 404-Not-Found

some text.

<br>
sssss

## **Project 1: Tank Trouble**

### Short Description
Tank Trouble is a fast‑paced arcade top‑down shooter where players command battle tanks inside destructible labyrinth arenas. Bullets ricochet off walls, power‑ups spawn randomly, and the environment evolves as walls are destroyed. Compete locally with up to four players in PvPvE or team battles. Simple controls hide deep strategic possibilities—master the ricochet, control power‑ups, and dominate the arena.

## Game Picture

## Team Members
| Name | GitHub Account | Main Responsibilities |
| :--- | :--- | :--- |
| Yixiang Lu| Renshengwuqu | Programmer |
| Yan Wei Hao | yanweihao136699-art | Art Designer, UI Creation |

---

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
