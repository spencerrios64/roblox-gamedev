---
name: save-systems
description: >
  Designs what and when a Roblox game saves: data schema, versioning and migration, autosave cadence,
  save on leave and BindToClose, session ownership and failure handling. Use when planning player
  data or fixing lost progress. For the DataStore API calls and limits use `roblox-datastores`.
---

# Save-system design for Roblox

This skill is the design layer: **what** to store and **when**. `roblox-datastores` owns the API,
budgets and retry code. Data is saved on the **server only**.

## Workflow

1. **Decide what is persistent:** currency, inventory, progress, settings, purchases. Do **not** save
   position, transient combat state or anything derivable.
2. **Write a schema** with a `version` field and defaults. Keep values small and plain (numbers,
   strings, booleans, arrays/dictionaries of those; no Instances, no mixed-key tables).
3. **Load once on join, hold in memory, save rarely:** read into a server table on `PlayerAdded`;
   mutate memory during play; write on a timer (60-300 s), on `PlayerRemoving`, and in `game:BindToClose`.
4. **Reconcile** loaded data with defaults so new fields appear for old players.
5. **Migrate** by version: apply `v1 -> v2 -> v3` functions in order, then bump `version`.
6. **Never overwrite on failed load.** If loading errored, do not let the player play with defaults and then save; kick, retry, or mark the session read-only.
7. **Guard against double sessions** (two servers saving the same key): use session locking via `UpdateAsync` or a library (`roblox-datastores`).
8. **Test:** join, earn, leave, rejoin; test BindToClose by stopping the server; test an old-version profile.

## Patterns

### Schema and migration

```lua
local DEFAULT = { version = 3, coins = 0, inventory = {}, settings = { music = 1 } }

local migrations = {
    [1] = function(d) d.inventory = d.inventory or {}; d.version = 2 end,
    [2] = function(d) d.settings = d.settings or { music = 1 }; d.version = 3 end,
}

local function reconcile(data, default)
    for k, v in default do
        if data[k] == nil then
            data[k] = type(v) == "table" and table.clone(v) or v
        end
    end
    return data
end

local function upgrade(data)
    while data.version < DEFAULT.version do
        migrations[data.version](data)
    end
    return reconcile(data, DEFAULT)
end
```

### Save triggers

```lua
Players.PlayerRemoving:Connect(save)
game:BindToClose(function()
    for _, plr in Players:GetPlayers() do task.spawn(save, plr) end
    task.wait(2)  -- or wait until all saves are confirmed done; the engine allows only limited shutdown time
end)
```

## Gotchas

- **Saving on every change** burns request budgets and throttles; batch via the timer.
- **Studio saves** need "Enable Studio Access to API Services" and can overwrite live data if you point at the live DataStore; use a separate test key prefix.
- **Dictionary with numeric keys** serializes as an array/with errors; use string keys.
- **Values over the per-key size limit** (about 4 MB) fail; split large worlds.
- **Failed load then save** erases a player's progress. Protect with a "loaded" flag.
- **Race on rejoin**: saving the old session after the new load; use session locks.
- **Not saving purchases** reliably: record receipts in `ProcessReceipt` before returning granted.
- **Client-trusted data** (client says "I have 1M coins") must never be saved; validate server-side.
- **No backups/versions**: use versioned DataStores or keep an undo snapshot for support.

## Related skills

`roblox-datastores` (API and limits), `roblox-networking`, `roblox-simulator-economy`, `rpg`, `survival-crafting`.
