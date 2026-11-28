---
name: tower-defense
description: >
  Tower defense in Roblox: waypoint paths, a single enemy mover loop, tower targeting with
  GetPartBoundsInRadius, server-validated placement, wave tables and economy. Use when building
  lane defense, wave survival or auto-battler-style games. For pathfinding on open maps use
  `game-ai`; for currency design `roblox-simulator-economy`.
---

# Tower defense in Roblox Studio

Simulate on the **server** with one manager loop. Use plain Parts or Models, not one Humanoid per enemy.

## Workflow

1. **Path:** a Folder of waypoint Parts named `1..N` (anchored, invisible, `CanCollide = false`). Enemies move along it.
2. **Enemy data** in a ModuleScript: health, speed, reward, model name, leak damage.
3. **Wave table:** list of `{enemy, count, interval}` per wave; a spawner coroutine runs the wave and waits for the next.
4. **Mover loop:** one `Heartbeat` connection advances every enemy toward its next waypoint using `dt`.
5. **Towers:** data for range, damage, rate, targeting mode (first, last, strongest, closest). Fire on a timer per tower, not every frame.
6. **Placement:** client sends a desired grid cell or position; server validates on-grid, free, affordable, not on the path, then spawns the tower and deducts cost.
7. **Win/lose:** base health at 0 loses; all waves cleared wins. Reward currency per kill and per wave.
8. **Test** with fast-forward (`Tuning` Attribute `GameSpeed`), many enemies, and tower selling.

## Patterns

### Enemy movement along waypoints

```lua
local enemies: {{model: Model, idx: number, hp: number, speed: number}} = {}
RunService.Heartbeat:Connect(function(dt)
    for i = #enemies, 1, -1 do
        local e = enemies[i]
        local target = waypoints[e.idx + 1]
        if not target then
            baseHealth -= e.leak; e.model:Destroy(); table.remove(enemies, i)
        else
            local pos = e.model:GetPivot().Position
            local to = target.Position - pos
            local step = e.speed * dt
            if to.Magnitude <= step then
                e.idx += 1
                e.model:PivotTo(CFrame.new(target.Position))
            else
                e.model:PivotTo(CFrame.lookAt(pos + to.Unit * step, target.Position))
            end
        end
    end
end)
```

### Targeting

```lua
local function pickTarget(tower, enemiesInRange)
    local best, bestProgress = nil, -1
    for _, e in enemiesInRange do
        local nextWp, lastWp = waypoints[e.idx + 1], waypoints[e.idx]
        if nextWp and lastWp then -- an enemy past the last waypoint is about to leak and be removed
            -- "first" = furthest along the path: whole segments done + fraction of the current one
            local segment = math.max((nextWp.Position - lastWp.Position).Magnitude, 0.001)
            local remaining = (nextWp.Position - e.model:GetPivot().Position).Magnitude
            local progress = e.idx + 1 - math.clamp(remaining / segment, 0, 1)
            if progress > bestProgress then best, bestProgress = e, progress end
        end
    end
    return best
end
```

Find candidates with `workspace:GetPartBoundsInRadius(tower.position, tower.range, overlapParams)` limited to an `Enemies` collision group/folder, or by iterating the enemies table with squared distance (faster for dozens).

## Gotchas

- **Per-enemy scripts and Humanoids** crash at wave sizes; use the single loop.
- **Replicating every movement step** is heavy; for large waves, replicate spawn time and path progress and let clients animate between waypoints.
- **Towers scanning every frame** waste CPU; use a per-tower timer with jitter.
- **Client-sent placement without checks** lets players build on the path or without money.
- **Leaked enemies** (died while idx changed) corrupt the array; iterate backwards when removing.
- **Different speeds with `dt` spikes** teleport enemies past waypoints; clamp `dt` and handle multiple waypoints per step.
- **Splash and DOT damage** double-count if you do not track who already took damage this tick.
- **Wave timers** drift if based on `task.wait`; use timestamps for scheduling.

## Related skills

`game-ai`, `roblox-networking`, `performance-optimization`, `roblox-simulator-economy`, `level-design`.
