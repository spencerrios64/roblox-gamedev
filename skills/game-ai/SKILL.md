---
name: game-ai
description: >
  NPC AI in Roblox: PathfindingService paths, Humanoid:MoveTo, perception with raycasts and view
  cones, simple state machines, network ownership of NPCs and tick budgeting. Use when building
  enemies, pets, shopkeepers or followers that walk, chase or patrol. For structured decision logic
  use `ai-behavior-trees-utility-ai`.
---

# Game AI in Roblox Studio

NPC logic runs on the **server**. Keep one manager that ticks all NPCs; do not give each NPC its own loop.

## Workflow

1. **Rig the NPC** with a `Humanoid` (or use a custom mover for swarms). Set `WalkSpeed`, `HipHeight`.
2. **Own it on the server:** `rootPart:SetNetworkOwner(nil)` so a nearby player's client does not simulate it.
3. **Pathfind** with `PathfindingService:CreatePath({AgentRadius, AgentHeight, AgentCanJump, AgentCanClimb, WaypointSpacing, Costs})`, `path:ComputeAsync(start, goal)`, then walk `path:GetWaypoints()`.
4. **Add a state machine** (Idle, Patrol, Chase, Attack, Return) with explicit transitions.
5. **Perceive cheaply:** distance check first, then view-cone dot product, then one raycast for line of sight.
6. **Tick budget:** decide every 0.2-0.5 s; only steer every frame if needed.
7. **Test** with multiple players, blocked paths, and an NPC pushed off the navmesh.

## Patterns

### Safe path following

```lua
local PathfindingService = game:GetService("PathfindingService")

local function walkTo(npc: Model, goal: Vector3): boolean
    local hum, root = npc:FindFirstChildOfClass("Humanoid"), npc:FindFirstChild("HumanoidRootPart")
    if not hum or not root then return false end
    local path = PathfindingService:CreatePath({ AgentRadius = 2, AgentHeight = 5, AgentCanJump = true })
    local ok = pcall(function() path:ComputeAsync(root.Position, goal) end)
    if not ok or path.Status ~= Enum.PathStatus.Success then return false end
    for _, wp in path:GetWaypoints() do
        if wp.Action == Enum.PathWaypointAction.Jump then hum.Jump = true end
        hum:MoveTo(wp.Position)
        if not hum.MoveToFinished:Wait() then return false end -- timed out (about 8 s) or blocked
    end
    return true
end
```

For moving targets, recompute on an interval (about 0.5 s) or when `path.Blocked` fires, not every frame.

### Perception: view cone plus line of sight

```lua
local function canSee(npc: Model, target: BasePart, fovDeg: number, range: number): boolean
    local root = npc.HumanoidRootPart
    local offset = target.Position - root.Position
    if offset.Magnitude > range then return false end
    local facing = math.deg(math.acos(math.clamp(root.CFrame.LookVector:Dot(offset.Unit), -1, 1)))
    if facing > fovDeg / 2 then return false end
    local params = RaycastParams.new()
    params.FilterDescendantsInstances = { npc }
    local hit = workspace:Raycast(root.Position, offset, params)
    return hit ~= nil and hit.Instance:IsDescendantOf(target.Parent)
end
```

### Single manager tick

```lua
local npcs: { [Model]: { state: string, nextThink: number } } = {}
game:GetService("RunService").Heartbeat:Connect(function()
    local now = os.clock()
    for npc, brain in npcs do
        if now >= brain.nextThink then
            brain.nextThink = now + 0.25 + math.random() * 0.1 -- jitter spreads load
            -- decide(npc, brain)
        end
    end
end)
```

## Gotchas

- **`ComputeAsync` yields and can fail**; always `pcall` and check `Status`.
- **Pathing every frame** is the top AI performance bug.
- **Network ownership of the NPC** passes to the nearest player by default, causing jitter and exploitable control; set it to the server.
- **`MoveToFinished` times out** after about 8 seconds; re-issue `MoveTo` for long legs.
- **Stuck on thin walls or ledges**: add `PathfindingModifier` areas, `PathfindingLink`s for doors/teleports, and a stuck timer that re-plans.
- **Perception through a rig's own parts** returns self-hits; exclude the NPC in `RaycastParams`.
- **Using Humanoids for hundreds of enemies** is expensive; use a simple CFrame mover or `AlignPosition` for swarms.
- **Not cleaning up** removed NPCs leaks entries in the manager table; remove on `Destroying`.
- **Damage/loot decisions** stay on the server.

## Related skills

`ai-behavior-trees-utility-ai`, `roblox-physics` (raycasts), `roblox-characters`, `performance-optimization`, `tower-defense`, `rpg`.
