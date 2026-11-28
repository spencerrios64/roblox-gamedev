---
name: survival-crafting
description: >
  Survival and crafting games in Roblox: hunger and thirst ticks, harvestable resource nodes,
  recipes, building placement, day-night cycle and persistent bases within DataStore size limits.
  Use when building survival, sandbox or base-building experiences. For item and inventory structure
  use `rpg`; for saving `save-systems`.
---

# Survival and crafting in Roblox Studio

Systems tick on the **server** at low frequency (about once per second), not per frame.

## Workflow

1. **Vitals:** health, hunger, thirst, stamina as Attributes on the `Player` (UI reads them; the server writes them).
2. **One survival loop:** a single `task.spawn` loop that loops all players each second and applies drains and regen.
3. **Resource nodes:** tagged Models (`Tree`, `Rock`) with HP; harvesting uses a Tool or `ProximityPrompt`, yields items, and respawns after a timer.
4. **Recipes:** a table `{output, inputs = {id = count}, station}`; the server checks the inventory, removes inputs, adds the output atomically.
5. **Building:** client sends a desired `CFrame`; the server snaps to a grid, checks overlap with `GetPartBoundsInBox`, range from the player, cost, then places.
6. **Day/night:** server drives `Lighting.ClockTime` forward; spawn hostile NPCs at night (`game-ai`).
7. **Persistence:** save inventory and a compact list of placed structures (type, grid cell, rotation) rather than every Part (`save-systems`).
8. **Test** starvation, full inventory, simultaneous harvesting by two players, and rejoin with a built base.

## Patterns

### Survival tick

```lua
task.spawn(function()
    while true do
        task.wait(1)
        for _, plr in Players:GetPlayers() do
            local hunger = (plr:GetAttribute("Hunger") or 100) :: number
            hunger = math.max(hunger - 0.2, 0)
            plr:SetAttribute("Hunger", hunger)
            local hum = plr.Character and plr.Character:FindFirstChildOfClass("Humanoid")
            if hum and hunger <= 0 then hum:TakeDamage(1) end
        end
    end
end)
```

### Atomic craft

```lua
local function craft(profile, recipe): boolean
    for id, n in recipe.inputs do
        if (profile.inventory[id] or 0) < n then return false end
    end
    for id, n in recipe.inputs do profile.inventory[id] -= n end
    profile.inventory[recipe.output] = (profile.inventory[recipe.output] or 0) + 1
    return true
end
```

### Grid snap

```lua
local GRID = 4
local function snap(p: Vector3): Vector3
    return Vector3.new(math.round(p.X / GRID) * GRID, p.Y, math.round(p.Z / GRID) * GRID)
end
```

## Gotchas

- **Per-player `while` loops** multiply; use one loop.
- **Placing by trusting client position** allows building through walls; validate distance and overlap.
- **Saving every Part** of large bases exceeds size limits and is slow; save a compact structure list and rebuild.
- **Resource respawn timers** based on `task.wait` per node scale poorly; use a timestamp table.
- **Partial crafts** on errors dupe or lose items; do all checks first, then mutate.
- **Day/night on the client** desyncs between players; the server owns the clock.
- **Griefing** (destroying others' bases): add ownership, tool-cupboard areas or claim rules.
- **Dropped items** accumulate; cap and despawn.

## Related skills

`rpg`, `save-systems`, `roblox-datastores`, `game-ai`, `procedural-gen`, `performance-optimization`.
