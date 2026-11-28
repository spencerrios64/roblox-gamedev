---
name: roguelike
description: >
  Roguelikes and run-based games in Roblox: seeded runs, room generation, per-run vs permanent
  progression, reserved servers or per-party instances, weighted item rolls and permadeath rules.
  Use when building dungeon crawlers, roguelites or survivors-style games. For generation techniques
  use `procedural-gen`.
---

# Roguelike / run-based game in Roblox Studio

A **run** is a self-contained session: new seed, temporary power-ups, permadeath. **Meta** progress
(unlocks, currency) persists across runs and is saved.

## Workflow

1. **Separate state:** `RunState` (in memory, discarded at run end) vs `Profile` (saved meta).
2. **Seed each run** with `Random.new(seed)` and log it (`procedural-gen`).
3. **Choose the instance model:**
   - **Single server, one player:** build the run under `workspace.Runs[userId]` and clean it up.
   - **Co-op / isolation:** `TeleportService:ReserveServer(placeId)` and teleport the party with the seed in `TeleportOptions`/`teleportData`.
4. **Generate rooms** from prefabs; guarantee a path to the exit; place enemies/loot using the run's `Random`.
5. **Items and modifiers:** data-driven definitions with stackable effects applied in a single stats pipeline (`rpg`).
6. **Permadeath:** on death, end the run, grant meta rewards, clear `RunState`, return to the hub.
7. **Tune difficulty by depth** with a table (enemy count and stat multipliers per floor).
8. **Test** a full run in minutes: debug skips to later floors and a fixed seed for repro.

## Patterns

### Run lifecycle

```lua
local function startRun(player: Player, seed: number)
    local run = { seed = seed, rng = Random.new(seed), floor = 1, items = {}, kills = 0 }
    runs[player] = run
    generateFloor(player, run)
end

local function endRun(player: Player, victory: boolean)
    local run = runs[player]; if not run then return end
    runs[player] = nil
    cleanupFloor(player)
    awardMeta(player, run, victory)  -- saved to the profile (save-systems)
end
Players.PlayerRemoving:Connect(function(p) endRun(p, false) end)
```

### Weighted choice of rewards

```lua
local function offer(rng: Random, pool: {{id: string, weight: number}}, count: number)
    local picks = {}
    for _ = 1, count do table.insert(picks, weighted(rng, pool)) end
    return picks
end
```

## Gotchas

- **Using global `math.random`** breaks seed reproducibility; use the run's `Random`.
- **Leaking the previous run's parts or connections** causes lag over time; clean up in `endRun`.
- **Saving run state** can duplicate rewards on rejoin; only save meta, and reward once.
- **Reserved servers** cost a teleport and are not instant; show a loading screen and handle teleport failure (`TeleportInitFailed`).
- **Unfair randomness** (three bad rolls in a row) feels broken; add pity or guaranteed slots.
- **Client-generated loot** is spoofable; the server rolls.
- **Difficulty spikes** from linear scaling; use a curve and test floors with a debug skip.
- **Instance size**: many unique rooms stress streaming; reuse prefabs (`performance-optimization`).

## Related skills

`procedural-gen`, `rpg`, `game-ai`, `save-systems`, `roblox-networking`, `performance-optimization`.
