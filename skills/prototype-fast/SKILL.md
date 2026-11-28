---
name: prototype-fast
description: >
  Quickly tests one Roblox game idea with greybox Parts and a few scripts: a one-hour loop, a tuning
  table in Attributes, kill criteria and what to skip. Use to answer "is this fun?" before building
  properly. Not for production architecture (`roblox-luau`) or a timed jam (`game-jam`).
---

# Fast prototyping in Roblox Studio

A prototype answers one question. Build only what that question needs and throw away the rest.

## Workflow

1. **Write the question** ("is dashing through enemies fun?") and a **kill criterion** ("if 3 testers
   do not repeat it in 5 minutes, drop it").
2. **Greybox:** one `Baseplate`, colored Parts, default character. No textures, no UI polish.
3. **One script per idea** in `ServerScriptService` (and one `LocalScript` only if input needs it).
4. **Expose tuning as Attributes** on a `Folder` named `Tuning` so you can edit values while playing (`Test > Run` / Play, then edit the Server view in Explorer).
5. **Play in 10-minute loops:** change one number, play, note the feel.
6. **Add feedback early** (`game-feel`): sound, a flash and a camera nudge change how an idea reads.
7. **Decide:** kill, change, or promote. Promotion means a rewrite with real structure.

## Patterns

### Live-tunable values

```lua
local tuning = workspace:WaitForChild("Tuning")      -- Folder with Attributes
local function get(name: string): number
    return tuning:GetAttribute(name) :: number
end
-- use: humanoid.WalkSpeed = get("WalkSpeed")
tuning:GetAttributeChangedSignal("WalkSpeed"):Connect(function() end)
```

### Spawn-a-thing playground

```lua
for i = 1, 20 do
    local p = Instance.new("Part")
    p.Size, p.Position, p.Anchored = Vector3.new(4, 4, 4), Vector3.new(i * 8, 3, 0), true
    p.BrickColor = BrickColor.Random()
    p.Parent = workspace
end
```

## Skip (on purpose)

DataStores, shops, menus, matchmaking, anti-exploit, final art, localization, and optimization.

## Gotchas

- **Prototype code that ships**: it becomes the foundation; plan the rewrite.
- **Testing alone** hides readability problems; hand it to someone without explaining.
- **Studio is lag-free**; if the idea involves multiple players, test `Clients and Servers`.
- **Tuning by editing code** is slow; use Attributes.
- **No kill criterion** means you keep polishing a bad idea.
- **Free-model scripts in a prototype** still run; audit them (`create-game-assets`).

## Related skills

`game-jam`, `game-feel`, `level-design`, `roblox-studio-workflow`, `game-docs`.
