---
name: procedural-gen
description: >
  Procedural generation in Roblox: seeded Random, math.noise terrain and Terrain voxels, room-graph
  dungeons from prefab Models, chunked generation without freezing the server, and sharing seeds
  between server and client. Use for random maps, dungeons, loot rolls and endless worlds. Not for
  hand-built maps (`level-design`).
---

# Procedural generation in Roblox Studio

Generate from a **seed** so the result is reproducible, debuggable and shareable. The server generates
authoritative geometry; clients receive it through normal replication (or regenerate cosmetics locally
from the same seed).

## Workflow

1. **Pick the seed** (`os.time()` or a saved value) and create `Random.new(seed)`. Use this object for everything; avoid global `math.random`.
2. **Choose the technique:** noise heightmap (terrain), room graph (dungeon), weighted tables (loot).
3. **Build from prefab Models** stored in `ServerStorage`; clone and `PivotTo` them into place.
4. **Chunk the work:** yield (`task.wait()`) every N operations so the server does not stall.
5. **Validate:** guarantee connectivity (BFS from start to exit), no overlaps, spawn on a safe floor.
6. **Log the seed** in the Output and as an Attribute so a bug can be reproduced.

## Patterns

### Noise heightmap into Terrain

```lua
local rng = Random.new(seed)
local ox, oy = rng:NextNumber(0, 1000), rng:NextNumber(0, 1000) -- offset avoids integer-coordinate zeros
local SCALE, HEIGHT, CELL = 0.05, 40, 4

for gx = 0, 63 do
    for gz = 0, 63 do
        local h = math.noise(gx * SCALE + ox, gz * SCALE + oy) * HEIGHT + HEIGHT / 2
        workspace.Terrain:FillBlock(
            CFrame.new(gx * CELL, h / 2, gz * CELL), Vector3.new(CELL, math.max(h, CELL), CELL), Enum.Material.Grass)
    end
    if gx % 4 == 0 then task.wait() end -- yield every few rows
end
```

### Room-graph dungeon

```lua
local rooms = ServerStorage.Rooms:GetChildren()
local placed, frontier = {}, { startCFrame }
for _ = 1, 12 do
    local at = table.remove(frontier)
    if not at then break end
    local prefab = rooms[rng:NextInteger(1, #rooms)]:Clone()
    prefab:PivotTo(at)
    -- skip if overlapping. Shrink by more than the Door parts are thick (they sit on the room
    -- edge and poke into the neighbour's box), or every second room is wrongly rejected.
    local size = prefab:GetExtentsSize()
    if #workspace:GetPartBoundsInBox(prefab:GetPivot(), size - Vector3.new(2, 2, 2)) == 0 then
        prefab.Parent = workspace.Dungeon
        table.insert(placed, prefab)
        for _, door in prefab.Doors:GetChildren() do table.insert(frontier, door.CFrame * CFrame.new(0, 0, -10)) end
    else
        prefab:Destroy()
    end
end
```

### Weighted loot

```lua
local function weighted(rng: Random, entries: {{id: string, weight: number}})
    local total = 0
    for _, e in entries do total += e.weight end
    local roll = rng:NextNumber(0, total)
    for _, e in entries do
        roll -= e.weight
        if roll <= 0 then return e.id end
    end
    return entries[#entries].id
end
```

## Gotchas

- **`math.noise` returns 0 at integer coordinates** (and is the same for the same input); always scale coordinates and add a seeded offset.
- **`math.randomseed`/`math.random`** is global and shared; use a `Random` object per system.
- **Generating thousands of Parts in one frame** freezes the server and times out joiners; yield and cap per chunk.
- **Terrain `FillBlock` per cell** is slow for large maps; use `Terrain:WriteVoxels` with a prebuilt region for bulk, or fewer, larger fills.
- **Streaming**: generated content must be parented to the Workspace for replication; with streaming on, clients load by distance.
- **Overlap checks against your own pieces** use `OverlapParams` that excludes the piece being tested.
- **Unwinnable layouts**: verify exit reachability and that required keys spawn before the doors they open.
- **Saving the world**: save the seed plus a list of player changes, not every Part.
- **Client/server divergence**: if both generate, use the same seed and the same algorithm and never read `os.clock()` inside generation.

## Related skills

`level-design`, `roguelike`, `performance-optimization`, `survival-crafting`, `save-systems`.
