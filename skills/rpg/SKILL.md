---
name: rpg
description: >
  RPG systems in Roblox: stats, leveling curves, server-authoritative inventory and equipment, damage
  formulas, loot tables, quests and cooldowns with saved progression. Use when building character
  progression, items, quests or abilities. For saving use `save-systems`/`roblox-datastores`; for
  conversations `dialogue-systems`.
---

# RPG systems in Roblox Studio

All progression state lives on the **server** and is saved in the player's profile. The client shows
UI and requests actions.

## Workflow

1. **Define data first:** `{level, xp, stats, inventory, equipment, quests}` in the profile schema (`save-systems`).
2. **Item definitions** in a ModuleScript keyed by id (`sword_01 = {name, slot, stats, stackable}`); inventories store ids and counts only.
3. **Stats pipeline:** base + level + equipment + buffs -> final stats, recomputed on change and mirrored to Attributes for UI.
4. **Damage formula** in one function used by every attack (`fps-shooter`, abilities).
5. **XP curve** like `xpToNext(level) = floor(100 * level^1.5)`; tune so early levels are minutes, later levels hours.
6. **Quests as state machines** (`NotStarted, Active, ReadyToTurnIn, Done`), advanced by server events (kill, collect, talk).
7. **Remotes** `UseItem`, `Equip`, `AbilityCast`: validate ownership, slot, level, cooldown (`roblox-networking`).
8. **Test** with a debug command that sets level and gives items; test relogging with partial progress.

## Patterns

### Inventory operations (server)

```lua
local function addItem(profile, itemId: string, count: number): boolean
    local def = Items[itemId]
    if not def or count <= 0 then return false end
    local inv = profile.inventory
    if def.stackable then
        inv[itemId] = (inv[itemId] or 0) + count
    else
        if countSlots(inv) >= profile.maxSlots then return false end
        inv[itemId] = (inv[itemId] or 0) + count
    end
    return true
end
```

### Damage

```lua
local function damage(attack: number, defense: number, rng: Random): number
    local raw = attack * (100 / (100 + defense))
    local variance = 0.9 + rng:NextNumber() * 0.2
    return math.max(1, math.floor(raw * variance))
end
```

### Cooldowns

```lua
local cooldowns: {[Player]: {[string]: number}} = {}
local function tryUse(player: Player, ability: string, cd: number): boolean
    local now = workspace:GetServerTimeNow()
    local c = cooldowns[player] or {}
    cooldowns[player] = c
    if (c[ability] or 0) > now then return false end
    c[ability] = now + cd
    return true
end
```

## Gotchas

- **Client-trusted stats or item ids** are exploited immediately; compute everything on the server.
- **Storing full item tables** (stats, names) in the save bloats data and blocks balance patches; store ids and unique rolls only.
- **Level-ups that skip multiple levels** need a loop.
- **Non-integer or negative counts** from remotes must be rejected.
- **Equipment visuals** are client-visible via the character (`Accessory`/welds) but the stats come from the server.
- **Quest state not saved** loses progress; persist it with the profile.
- **Float drift** in cooldowns: use `workspace:GetServerTimeNow()` or `os.clock()` consistently.
- **Balance by guess**: build a spreadsheet or a script that simulates a fight at each level.

## Related skills

`save-systems`, `roblox-datastores`, `dialogue-systems`, `roblox-networking`, `game-ai`, `roblox-ui`, `survival-crafting`.
