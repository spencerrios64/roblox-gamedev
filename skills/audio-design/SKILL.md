---
name: audio-design
description: >
  Roblox audio: Sound instances, SoundGroups for mixing, 3D rolloff, SoundService reverb, preloading
  with ContentProvider, effect instances (reverb, EQ, compressor), music and ambience, and sound
  permissions. Use when adding or fixing SFX, music, ambience or mixing. Not for visual feedback
  (`game-feel`) or UI layout (`game-ui-ux`).
---

# Audio design in Roblox Studio

Play sounds on the **client** for local feedback (instant, no network); play on the **server** only
for sounds everyone must hear from one authoritative source (and accept the latency). Audio assets
must be uploaded to Roblox and usable by your experience.

## Workflow

1. **Plan buses:** create `SoundGroup`s under `SoundService` (`Music`, `SFX`, `UI`, `Ambience`). Set each `Sound.SoundGroup` so the player can adjust categories.
2. **Choose 2D vs 3D.** A `Sound` parented to a `BasePart`/`Attachment` is positional (uses `RollOffMode`, `RollOffMinDistance`, `RollOffMaxDistance`); a `Sound` in `SoundService` or `PlayerGui` is non-positional.
3. **Preload** important sounds so first play is not delayed: `ContentProvider:PreloadAsync({sound, ...})`.
4. **Vary repeated sounds:** randomize `PlaybackSpeed` (about 0.95-1.05) and pick from a few variants.
5. **Add environment** with `SoundService.AmbientReverb` or `ReverbSoundEffect` / `EqualizerSoundEffect` / `CompressorSoundEffect` children on a group.
6. **Verify** by playing with headphones and with phone speakers; check nothing clips and dialogue/UI stays audible over music.

## Patterns

### One-shot at a position (client)

```lua
local Debris = game:GetService("Debris")
local function playAt(template: Sound, position: Vector3)
    local anchor = Instance.new("Part")
    anchor.Anchored, anchor.CanCollide, anchor.CanQuery, anchor.Transparency = true, false, false, 1
    anchor.Size = Vector3.one * 0.1
    anchor.Position = position
    anchor.Parent = workspace
    local s = template:Clone()
    s.PlaybackSpeed = 0.95 + math.random() * 0.1
    s.Parent = anchor
    s:Play()
    Debris:AddItem(anchor, s.TimeLength / s.PlaybackSpeed + 0.1)
end
```

### Music crossfade

```lua
local TweenService = game:GetService("TweenService")
local function crossfade(old: Sound?, new: Sound, seconds: number)
    new.Volume = 0
    new:Play()
    TweenService:Create(new, TweenInfo.new(seconds), {Volume = 0.5}):Play()
    if old then
        local t = TweenService:Create(old, TweenInfo.new(seconds), {Volume = 0})
        t.Completed:Once(function() old:Stop() end)
        t:Play()
    end
end
```

### Master volume per category

```lua
game:GetService("SoundService").SFX.Volume = 0.8  -- SoundGroup named "SFX"
```

## Gotchas

- **Asset permissions:** an audio asset your experience cannot use fails silently or with a warning in Output. Use assets you own (or group-owned), or ones the Creator Store marks usable.
- **`Sound.Loaded` / `TimeLength = 0`** means the asset has not loaded yet; wait for `Loaded` or preload.
- **Overlapping identical sounds** stack and clip; limit concurrent instances or reuse one `Sound` and `:Play()` after `:Stop()`.
- **Server-played footsteps and UI sounds** lag; play them locally.
- **Looped sounds that never stop** leak across respawns; parent them to the character or clean up on `Destroying`.
- **Rolloff defaults** may be too tight or wide; set `RollOffMaxDistance` per sound type.
- **Music that never ducks** hides dialogue; tween the Music group's volume down while dialogue plays.
- **Autoplay on join** can start before the UI and can be blocked or abrupt; fade in.
- **Audio moderation:** uploads are reviewed; expect delays and possible rejection.

## Related skills

`game-feel` (feedback bundle), `dialogue-systems`, `level-design` (ambience zones), `performance-optimization`, `create-game-assets`.
