---
name: level-design
description: >
  Level and map design in Roblox Studio: scale in studs, jump and gap metrics, greyboxing with Parts,
  spawns and checkpoints, Terrain, lighting, streaming-friendly structure and playtest loops. Use
  when building or reviewing a map, obby course, arena or hub. Not for procedural generation
  (`procedural-gen`) or script logic (`roblox-luau`).
---

# Level design in Roblox Studio

Design in studs. The default character is about 5 studs tall and 2 wide; WalkSpeed is 16 studs/s.

## Workflow

1. **Greybox first** with plain Parts and Terrain. No textures, no detail until it plays well.
2. **Check numbers against movement** (see table). Verify with a test character and `Test > Play Here`.
3. **Guide the player** with light, color, silhouettes and open paths; avoid text signs as the main guide.
4. **Structure for the engine:** group content in named Folders/Models (`Map/Zone1/...`), set
   `Model.ModelStreamingMode` where `StreamingEnabled` is on, and keep gameplay-critical parts `Atomic`/`Persistent`.
5. **Tag, do not name-hunt.** Use `CollectionService` tags and Attributes (`Checkpoint`, `KillBrick`, `SpawnPoint`) so scripts find things without hard-coded paths.
6. **Add spawns and checkpoints** (`SpawnLocation`, `Team`/`Neutral`, `RespawnLocation`).
7. **Light it last:** `Lighting`, `Atmosphere`, `Sky`; check the cost of the Lighting Technology setting on mobile (a Studio
   property in the Lighting window; scripts cannot read or set it).
8. **Playtest** with someone who has not seen it; watch where they stop or fall off.

### Movement metrics (default Humanoid)

| Metric | Value | Design rule |
|---|---|---|
| Jump height | about 7 studs (JumpHeight 7.2) | max wall/step 5-6 studs |
| Max jump gap | about 8 studs at full run | use 5-7 for fair, 8+ only for hard |
| Walk speed | 16 studs/s | corridor length vs time to cross |
| Character width | about 2 studs | doors at least 6 wide, 8-10 tall |
| Ladder/ramp | slope under about 50° | steeper slides |

If you change `WalkSpeed`, `JumpHeight` or `Workspace.Gravity`, recompute (`physics-tuning`).

## Patterns

### Tagging with a script

```lua
local CollectionService = game:GetService("CollectionService")
for _, part in CollectionService:GetTagged("KillBrick") do
    part.Touched:Connect(function(hit)
        local hum = hit.Parent and hit.Parent:FindFirstChildOfClass("Humanoid")
        if hum then hum.Health = 0 end
    end)
end
```

(Also connect `GetInstanceAddedSignal` for parts streamed or created later.)

### Zone triggers without Touched

Use `workspace:GetPartBoundsInBox(cframe, size, overlapParams)` on a timer (5-10 Hz), or an invisible
anchored part with `CanCollide = false`, `CanQuery = true` and `Touched`, for ambience/music zones.

## Gotchas

- **Unanchored map parts** fall or get pushed; anchor everything not meant to move.
- **Jump gaps tuned to "barely possible"** frustrate mobile players with lag; leave margin.
- **Giant single meshes** hurt streaming and memory; split into regions.
- **Overlapping co-planar parts** z-fight (flicker); offset by 0.01-0.05.
- **Spawn too close to hazards** causes spawn-kill; add a short `ForceField`.
- **Hidden gameplay-critical parts** may not be streamed in near the player; mark them `Persistent` or keep them within radius.
- **Collision on decor** (`CanCollide = true` on every leaf) snags the character and costs physics.
- **No fall barrier** lets players fall forever; set `Workspace.FallenPartsDestroyHeight` or a kill floor.
- **Terrain vs Parts:** Terrain streams and is cheap for organic ground; heavy detail belongs in meshes.

## Related skills

`platformer`, `physics-tuning`, `performance-optimization`, `procedural-gen`, `camera-systems`, `create-game-assets`.
