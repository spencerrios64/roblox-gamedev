---
name: performance-optimization
description: >
  Finds and fixes Roblox performance problems: MicroProfiler, Developer Console, StreamingEnabled,
  part and mesh cost, per-frame script cost, memory, remote traffic, object pooling and Parallel
  Luau. Use when a place has low FPS, long load times, memory warnings, server lag or mobile
  crashes. Not for physics feel (`physics-tuning`) or save throttling (`roblox-datastores`).
---

# Performance optimization in Roblox Studio

Measure, change one thing, measure again. Mobile is the budget: if a mid-range phone holds 30+ FPS,
everything else is fine.

## Workflow

1. **Reproduce and measure.** Open the **MicroProfiler** (Ctrl+F6 in Studio or in-game), the
   **Developer Console** (F9; tabs for Memory, Network, Script Performance, Server Stats) and the
   Studio **Stats** overlay (Ctrl+Shift+F2). Note FPS, frame time, instance count, memory.
2. **Classify the bottleneck:** render (many parts, lights, particles, transparency overdraw), script
   (long `Heartbeat` time), physics (many unanchored parts, constraints), network (remote spam,
   replication), or memory (textures, meshes, leaked connections).
3. **Fix the biggest cost first**, then re-measure.
4. **Test on low-end:** Studio device emulator is not a performance proxy; ask for a real phone result.

## Patterns and fixes

### Render

- Turn on **`Workspace.StreamingEnabled`** for big maps; tune `StreamingMinRadius`/`StreamingTargetRadius`. Verify scripts use `WaitForChild` and `ModelStreamingMode`.
- Set decorative parts `CanCollide = false`, `CanQuery = false`, `CanTouch = false`, `Anchored = true`, `CastShadow = false` if small.
- Use MeshParts with `CollisionFidelity = Box` or `Hull` and a lower `RenderFidelity` where appropriate.
- Keep lights, `ParticleEmitter` rates and transparent overlapping parts few.

### Scripts: one loop, not one per object

```lua
-- Bad: a RunService connection per NPC.
-- Good: one loop over a registry; tag objects with CollectionService.
local RunService = game:GetService("RunService")
local CollectionService = game:GetService("CollectionService")

local spinners: {BasePart} = CollectionService:GetTagged("Spinner")
CollectionService:GetInstanceAddedSignal("Spinner"):Connect(function(i) table.insert(spinners, i) end)
CollectionService:GetInstanceRemovedSignal("Spinner"):Connect(function(i) -- also fires when the part is destroyed
    local k = table.find(spinners, i)
    if k then table.remove(spinners, k) end
end)

RunService.Heartbeat:Connect(function(dt)
    for _, p in spinners do p.CFrame *= CFrame.Angles(0, dt, 0) end
end)
```

Throttle expensive checks (AI perception, UI refresh) to 5-10 Hz with an accumulator instead of every frame.

### Pooling

```lua
local pool: {BasePart} = {}
local function get(template: BasePart): BasePart
    local p = table.remove(pool) or template:Clone()
    return p
end
local function release(p: BasePart)
    p.Parent = nil
    table.insert(pool, p)
end
```

Pool bullets, damage numbers and VFX instead of `Instance.new` / `:Destroy` churn.

### Parallel Luau (CPU-heavy pure computation)

Put work in a `Script` under an `Actor`, call `task.desynchronize()` for read-only computation (raycasts, math),
then `task.synchronize()` before writing to Instances.

## Gotchas

- **`while true do task.wait() end` per object** is the classic server killer; use a shared loop.
- **Leaked connections**: an unbroken `:Connect` per respawn or per UI open grows forever; store and `Disconnect`.
- **Streaming off** on a large map loads everything for every player and crashes phones.
- **High-res textures** (SurfaceAppearance maps, large images) dominate memory; downscale to what is visible.
- **Remote spam** (per-frame `FireServer`, firing every `Heartbeat`) floods the network; batch or send on change.
- **`FindFirstChild`/`GetDescendants` in `Heartbeat`** scans the tree every frame; cache references.
- **Replicating cosmetic effects from the server** costs bandwidth; spawn VFX locally from a small event.
- **`Debris:AddItem` with huge counts** is fine, but forgotten clones leak; give every spawned thing an owner and cleanup.
- **Profile in the right place**: the server and client have different profilers/consoles.

## Related skills

`physics-tuning`, `roblox-networking` (remote traffic), `roblox-luau` (connection ownership), `level-design`, `create-game-assets` (mesh and texture budgets).
