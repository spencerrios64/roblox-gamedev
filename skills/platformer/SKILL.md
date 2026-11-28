---
name: platformer
description: >
  Platformers and obbies in Roblox: jump metrics, coyote time and jump buffering, checkpoints and
  stage tracking, kill bricks, moving and falling platforms, timers and anti-skip checks. Use when
  building obstacle courses, parkour or 3D platformers. Not for general input binding
  (`input-systems`) or level layout theory (`level-design`).
---

# Platformer / obby in Roblox Studio

The default Humanoid already jumps, climbs and respawns. Most work is level metrics, checkpoints and
making the server the judge of progress.

## Workflow

1. **Fix movement numbers first** (`physics-tuning`): `JumpHeight`, `WalkSpeed`, `Gravity`. Build the course to those.
2. **Lay out stages** in order in a Folder, each with a checkpoint (`SpawnLocation` with `Neutral = false` or a tagged part).
3. **Track progress on the server** in `leaderstats.Stage`; only accept checkpoints in order.
4. **Set respawn:** `player.RespawnLocation = checkpointSpawn` when the player reaches it.
5. **Hazards:** kill bricks, lasers, spinners, moving platforms (see patterns).
6. **Feel:** add coyote time and a jump buffer (`input-systems`), landing dust (`game-feel`).
7. **Test on mobile**, where precision is lower and fair gaps are shorter.

## Patterns

### Ordered checkpoints

```lua
local Players = game:GetService("Players")
local CollectionService = game:GetService("CollectionService")

for _, cp in CollectionService:GetTagged("Checkpoint") do
    local order = cp:GetAttribute("Order") :: number
    cp.Touched:Connect(function(hit)
        local plr = Players:GetPlayerFromCharacter(hit.Parent)
        if not plr then return end
        local stage = plr.leaderstats.Stage
        if order == stage.Value + 1 then
            stage.Value = order
            plr.RespawnLocation = cp -- cp must be a SpawnLocation
        end
    end)
end
```

### Kill brick

```lua
brick.Touched:Connect(function(hit)
    local hum = hit.Parent and hit.Parent:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then hum.Health = 0 end
end)
```

### Moving platform that carries players

Use an unanchored part driven by a `Servo` `PrismaticConstraint` or `AlignPosition` and keep it on the
server (`SetNetworkOwner(nil)`); characters standing on physically driven parts move with them. Test
before choosing; moving an anchored part with CFrame tweens may not carry the player reliably.

### Run timer

```lua
-- server: store os.clock() at start, compute elapsed at finish, validate against stage count
local start = os.clock()
-- on finish: local elapsed = os.clock() - start
```

## Gotchas

- **Gaps at the physical limit** are unfair, especially on touch. Leave margin (`level-design`).
- **Touched fires multiple times**; debounce per player.
- **Skipping stages** by teleport or clipping: accept only the next stage and compare position/time plausibility.
- **`SpawnLocation` in `Neutral`/team mismatch** spawns the player elsewhere; set `Neutral = true` or matching `TeamColor`.
- **`RespawnLocation` unset after rejoin** resets progress; save the stage (`roblox-datastores`) and restore it.
- **Client-owned kill checks** let exploiters ignore hazards; keep hazard logic on the server.
- **Thin collision** lets fast characters clip through; use thick parts.
- **Too many moving parts** costs performance; share a single loop (`performance-optimization`).

## Related skills

`level-design`, `physics-tuning`, `input-systems`, `game-feel`, `roblox-characters`, `roblox-datastores`.
