# The Crystal of Aldoria

A 3D fantasy wave-defense game made in Unity. You play a sword-wielding hero who must defend the Crystal of Aldoria against waves of soldiers, mages and dragons across two levels. Every level is harder than the last, and the hero grows stronger between levels by choosing upgrades.

> Final project for CCOM 4302—0U1.

---

## Table of contents

1. [Team](#team)
2. [Game overview](#game-overview)
3. [Story](#story)
4. [Controls](#controls)
5. [Getting started](#getting-started)
6. [Project configuration](#project-configuration)
7. [Architecture](#architecture)
8. [Systems in detail](#systems-in-detail)
9. [Code examples](#code-examples)
10. [Optimization and error handling](#optimization-and-error-handling)
11. [Screenshots and demo](#screenshots-and-demo)
12. [Known issues and roadmap](#known-issues-and-roadmap)
13. [Credits](#credits)

---

## Team
- Gianna Garcia 

Task assignment and progress are tracked with GitHub Issues and the Projects board

---

## Game overview

| | |
|---|---|
| **Genre** | Wave-based defense / action / Third person shooter |
| **Engine** | Unity 3D |
| **Language** | C# |
| **Players** | Single player |
| **Levels** | 2 (slimes and turtles → mages and dragons) |

### Core loop

1. Enemies spawn in waves and head for the **Crystal** (the base).
2. If an enemy sees the hero, it chases and attacks the hero instead.
3. The hero fights with a sword. Each kill gives score.
4. When every wave is cleared, the level is complete.
5. The next level starts with stronger enemies. Clear both to win.
6. The game is lost if the **hero dies**.

### Levels

| Level | Zone | Enemies |
|---|---|---|---|
| 1 | The Withered Forest | Slimes & Turtles |
| 2 | The River Ford | Mages & Dragons |

Difficulty is controlled per scene through the `WaveSpawner` components (prefab, start time, end time, spawn rate), so each level can be balanced without changing code.

---

## Story

The forest of Aldoria lives by the light of the Crystal. The archmage **Malakar**, once the royal advisor, wants to put that light out and rule in the dark. He sends three armies one after another: soldiers, 
fallen mages and dragons under his control. Only one guardian remains between the kingdom and the darkness: the hero.

> Names and story are a working draft and may change.

---

## Controls

Controls use Unity's **Input System**. The defaults below depend on the bindings in the project's Input Actions asset.

| Action | Input action | Default binding |
|---|---|---|
| Move | `Move` | **[WASD / left stick]** |
| Turn | `Look` | **[Mouse X / right stick]** |
| Sword attack | `Fire` | **[Left click / button]** |

The cursor is locked during gameplay. It is released automatically in the upgrade menu and on the win/lose screens.

---

## Getting started

### Requirements

- **Unity [version]** (use the exact version from `ProjectSettings/ProjectVersion.txt`)
- Packages (Package Manager):
  - **Input System**
  - **TextMeshPro** (included with Unity UI)
  - **AI Navigation** (NavMesh)
  - Dungeon Madon Low Poly Assets in Unity Store
- Git

### Run the project

```bash
git clone [repository URL]
cd [repository folder]
```

1. Open **Unity Hub** → **Add** → select the cloned folder.
2. Open it with the Unity version listed above. The first import can take a few minutes.
3. Open `Assets/Scenes/Level1.unity`.
4. Press **Play**.

To play the full game, start from **Level1**. It resets the run, and each level then loads the next one.

### Build settings

Add these scenes to **File → Build Profiles (Build Settings)**:

`Level1`, `Level2`, `Level3`, `WinScene`, `LoseScene`

The scene names must match the names written in the `WavesGameMode` and `ResultScreen` components.

---

## Project configuration

Things that must be set up in the editor for the game to work.

### Layers

| Layer | Used by |
|---|---|
| `Player` | Hero. Must be included in each enemy's `sight → Objects Layer`. |
| `Enemy` | Monsters. Must be included in `PlayerMelee → Enemy Layers`. |
| `Obstacles` | Rocks, trees and walls that block line of sight (`sight → Obstacles Layer`). |

### Hero prefab

- `Rigidbody` (Use Gravity on, rotation X/Z frozen) and a `Collider`
- `PlayerInput` (Behavior: **Send Messages**)
- `PlayerMovement`, `PlayerMelee` and `PlayerProgression` on the **same GameObject as `PlayerInput`**
- `Life`
- An empty child object, the **Attack Point**, placed in front of the hero and assigned in `PlayerMelee`

### Enemy prefab

- `NavMeshAgent` (no non-kinematic Rigidbody)
- A `Collider`, `Life`, `Enemy`, `ScoreOnDeath`
- A child with `EnemyFSM` and `sight`
- Layer set to `Enemy`
- **Melee enemies:** leave `bulletPrefab` empty and use small attack distances (1.5–2).
- **Ranged enemies (mages, dragons):** assign a `bulletPrefab` (a projectile with `ForwardMovement`, `ContactDamager` and `AutoDestroy`).

### Animator parameters

Hero and enemies use the same parameter names, which are case-sensitive:

| Parameter | Type | Used for |
|---|---|---|
| `Speed` | Float | Idle ↔ walk |
| `Attack` | Trigger | Attack animation |

Disable **Apply Root Motion** on every Animator.

### Scene requirements

| Object | Components |
|---|---|
| `GameManagers` | `EnemiesManager`, `WavesManager`, `ScoreManager` |
| Game mode | `WavesGameMode` (player life, base life, next level scene) |
| Spawn points | One `WaveSpawner` per wave, placed on the baked NavMesh |
| Environment | Colliders on terrain, rocks and trees. **Bake the NavMesh** after any change. |


### Result screens

`WinScene` and `LoseScene` each need a Canvas with TextMeshPro texts, and buttons.
---

## Architecture

### Game flow

```mermaid
flowchart LR
    L1[Level1] --> L2[Level2]
    L2 --> WIN[WinScene]
    L1 -- hero dies / Crystal destroyed --> LOSE[LoseScene]
    L2 -- hero dies / Crystal destroyed --> LOSE
    L3 -- hero dies / Crystal destroyed --> LOSE
    LOSE -- Retry --> L1
    LOSE -- Restart game --> L1
    W -- Play again --> L1
```

*Retry reloads the level where the player lost; the other buttons start a new run from Level1.*

### Design patterns

| Pattern | Where | Why |
|---|---|---|
| **State machine** | `EnemyFSM` (`GoToBase`, `ChasePlayer`, `AttackPlayer`, `AttackBase`) | Clear, debuggable enemy behavior |
| **Singleton (per scene)** | `EnemiesManager`, `WavesManager`, `ScoreManager`, `PlayerProgression` | Single access point for the level's shared state |
| **Observer / events** | `UnityEvent` (`Life.onDeath`, `onDamaged`, manager `onChanged`) and a C# `event` (`ScoreManager.onKillRegistered`) | Systems stay decoupled: UI, score and XP react without direct references |
| **Static data holder** | `GameSession` | Keeps score and hero progress between scenes |
| **Data in the Inspector** | `WaveSpawner`, `UpgradeOption` list | Balance difficulty and upgrades without recompiling |

### Script overview

| Script | Responsibility |
|---|---|
| `Life` | Health for any entity (hero, enemies, Crystal). Provides `TakeDamage`, `Heal`, `IncreaseMax` and the `onDeath` / `onDamaged` events. |
| `PlayerMovement` | Rigidbody-based movement and rotation using the Input System. |
| `PlayerMelee` | Sword attack: an overlap sphere at the attack point damages enemies, with cooldown and animation trigger. |
| `PlayerAnimation` | Sends the hero's speed to the Animator. |
| `PlayerProgression` | Experience, hero level, random upgrade choices, persistence of bonuses. |
| `UpgradeMenu` | UI panel where the player picks an upgrade. |
| `Enemy` | Registers the enemy in `EnemiesManager` while alive. |
| `EnemyFSM` | Enemy AI: go to the Crystal, chase and attack the hero, attack the Crystal. Melee or ranged. |
| `sight` | Vision cone sensor with obstacle checks. |
| `EnemiesManager` / `WavesManager` | Track living enemies and active waves. |
| `WaveSpawner` | Spawns a prefab at a fixed rate between a start and end time. |
| `WavesGameMode` | Win/lose rules, level transitions, upgrade step before the next level. |
| `GameSession` | Static data shared across scenes (score, kills, levels completed, hero progress). |
| `ScoreManager` / `ScoreOnDeath` | Score and kill tracking per level. |
| `ResultScreen` | Win/lose screen: shows results and handles the buttons. |
| `ContactDamager`, `ContactDestroyer`, `AutoDestroy`, `ForwardMovement` | Projectile building blocks. |
| `SetupChecker` | Temporary debugging tool that reports missing components in Play mode. |

### Suggested folder structure

```
Assets/
├── Scenes/        Level1, Level2, WinScene, LoseScene
├── Scripts/
├── Prefabs/       Hero, Enemies, Projectiles
├── Animations/
├── Models/
├── Materials/
└── UI/
```

---

## Systems in detail

### Enemy AI (`EnemyFSM` + `sight`)

```
GoToBase ──sees hero──▶ ChasePlayer ──in range──▶ AttackPlayer
   │  ▲                     │  ▲                       │
   │  └──hero lost──────────┘  └─────out of range──────┘
   │
   └──reaches the Crystal──▶ AttackBase
```

- Movement uses a **NavMeshAgent**.
- `sight` finds targets in a radius, checks the view angle and uses a line cast to make sure no obstacle blocks the view.
- The attack is **melee** by default (applies `meleeDamage` to the target's `Life`). If a `bulletPrefab` is assigned, the enemy shoots instead, which allows ranged mages and dragons.

### Combat (`PlayerMelee` + `Life`)

On click, the hero starts the attack animation and, after `hitDelay`, an `OverlapSphere` at the attack point finds colliders in the enemy layers. Each one that has a `Life` takes `damage` through `TakeDamage`. `Life` fires `onDeath` once and destroys the object, and `ScoreOnDeath` listens to that event.

### Waves and level rules (`WaveSpawner`, `WavesGameMode`)

Each `WaveSpawner` registers itself in `WavesManager` and spawns until its `endTime`. Each enemy registers in `EnemiesManager`. `WavesGameMode` listens to both: when there are **no active waves and no living enemies**, the level is complete. It saves the score in `GameSession`, lets the player pick upgrades and loads the next scene (or `WinScene` after the last level).

---

## Code examples

### Dealing damage

Any source of damage uses `TakeDamage`, which handles events and death in one place:

```csharp
Life life = other.GetComponentInParent<Life>();
if (life != null)
{
    life.TakeDamage(25f);
}
```

### Reacting to a death without coupling

```csharp
// ScoreOnDeath.cs
void Awake()
{
    Life life = GetComponent<Life>();
    life.onDeath.AddListener(GivePoints);
}

void GivePoints()
{
    if (ScoreManager.instance != null)
        ScoreManager.instance.RegisterKill(amount);   // also feeds experience
}
```

### Adding a new upgrade (no code)

Select the hero → `PlayerProgression` → **Upgrade Pool** → **+**:

| Field | Example |
|---|---|
| Title | Iron Skin |
| Description | +40 max health |
| Type | `MaxHealth` |
| Value | `40` |

For `MoveSpeed` and `AttackSpeed`, the value is a percentage in decimals (`0.1` = +10%).

### Adding a new level (no code)

1. Duplicate `Level2` and rename it, for example `Level3`.
2. Change the enemy prefabs and the spawner settings.
3. On `Level2`, set `Next Level Scene` to `Level3`, and clear it on `Level3`.
4. Add the scene to Build Settings.

---

## Optimization and error handling

### Optimization

- `sight` scans every **0.1 s** instead of every frame, and uses `OverlapSphereNonAlloc` with a reusable buffer, so it creates no garbage per scan.
- The `Base` object is found **once** and cached, not once per enemy per frame.
- No `Find` or `GetComponent` calls in `Update` loops.
- State logic in `EnemyFSM` uses a `switch`, with no per-frame logging.
- Hash IDs (`Animator.StringToHash`) are cached instead of using strings every frame.

**[TODO: add Profiler screenshots before/after optimizing, and the measured FPS.]**

### Error handling

- Missing references (spawner without prefab, no `WavesManager`, no attack point, no `Life`) log a clear error and disable the component instead of crashing.
- Singletons guard against duplicates and against being accessed after the scene has been unloaded.
- `Life` ignores damage once the entity is dead, so `onDeath` fires only once.
- `WavesGameMode` uses a `levelEnded` flag so a scene can't be loaded twice.
- `ResultScreen` restores `Time.timeScale` and the cursor.

---

## Screenshots and demo

<!-- TODO: replace with real captures -->

| Level 1 | Level 2 | 
|---|---|---|
| ![Level 1](docs/level1.png) | ![Level 2](docs/level2.png) |

| Win screen | Lose screen |
|---|---|---|
| ![Win](docs/win.png) | ![Lose](docs/lose.png) |


---

## Known issues and roadmap

**Planned improvements**

- [ ] Boss enemy at the end of each level
- [ ] Object pooling for enemies and projectiles
- [ ] On-screen HUD: health bar, experience bar, hero level
- [ ] Death animations and sound effects
- [ ] Main menu and pause menu
- [ ] Save/load progress

**Known issues**

- Sometimes the player gets stuck and doesnt move and needs to be reset.
- Sometimes root motion is turned on when it needs to be turned off.

---

## Credits

- **Assets:** Dungeon Madon on Unity Asset Store
- **Tools:** Unity, Git/GitHub.
