---
name: game-feel
description: >
  Adds juice to a working Roblox mechanic: camera shake, hit-stop via animation speed, TweenService
  pops, Highlight flashes, ParticleEmitter bursts and knockback. Use when a hit, jump, pickup or
  button press works but feels flat or weightless. Not for camera follow (`camera-systems`), input
  buffering (`input-systems`), HUD layout (`game-ui-ux`) or sound mixing (`audio-design`).
---

# Game feel (juice) in Roblox Studio

Feedback is several small, brief responses fired together on one event. Roblox has no global time
scale, so "hit-stop" freezes the animations of the two characters involved. Juice is cosmetic: it runs
on the **client** and never changes server-authoritative state (damage, health, position).

## Workflow

1. **Find the event.** The server decides a hit landed; it tells the involved clients with a
   RemoteEvent (`roblox-networking`) carrying a tier and a position. Never run juice from the server.
2. **Assign a tier** and play that tier's bundle from one `feedback(tier, position)` function.
3. **Start with 2-3 channels** (sound, particles, shake). Add more only until the event reads.
4. **Ease everything that moves** with `TweenService`. Use `Back`/`Out` for pops, `Quad`/`Out` for
   settling, `In` only for anticipation.
5. **Add accessibility settings**: shake strength, reduce flashing. Store them in Attributes on the
   local `Player` or in your settings DataStore (`roblox-datastores`).
6. **Verify.** Fire the event twice 30 ms apart in a Play test (`Test > Clients and Servers`), check
   the camera returns to rest and nothing stays scaled or tinted. With Studio MCP, read
   `get_console_output` afterwards.

| Tier | Shake trauma | Hit-stop | Particles | Extra |
|---|---|---|---|---|
| small | 0.1-0.2 | none | 0-4 | tick sound |
| medium | 0.3-0.5 | 0.04-0.06 s | 6-12 | flash |
| large | 0.7-1.0 | 0.10-0.15 s | 20-40 | flash, FOV punch |

## Patterns

### Camera shake from decaying trauma (client ModuleScript)

```lua
-- StarterPlayerScripts/CameraShake (ModuleScript, required by a LocalScript)
local RunService = game:GetService("RunService")
local camera = workspace.CurrentCamera

local trauma, t = 0, 0
local DECAY, MAX_OFFSET, MAX_ROLL = 1.2, Vector3.new(0.4, 0.3, 0), math.rad(2)
local strength = 1 -- player setting 0..1

local CameraShake = {}
function CameraShake.add(amount: number)
    trauma = math.clamp(trauma + amount, 0, 1) -- hits add; they do not reset
end

-- Run after the default camera script so we offset its result instead of fighting it.
RunService:BindToRenderStep("CameraShake", Enum.RenderPriority.Camera.Value + 1, function(dt)
    if trauma <= 0 then return end
    trauma = math.max(trauma - DECAY * dt, 0)
    t += dt * 30
    local shake = trauma * trauma * strength
    -- summed sines at unrelated rates: smooth, never a per-frame random buzz
    local offset = Vector3.new(math.sin(t * 1.7) * MAX_OFFSET.X, math.sin(t * 2.3) * MAX_OFFSET.Y, 0) * shake
    camera.CFrame *= CFrame.new(offset) * CFrame.Angles(0, 0, math.sin(t * 1.1) * MAX_ROLL * shake)
end)

return CameraShake
```

### Hit-stop by freezing animation tracks

```lua
local stopId = 0
local function hitStop(humanoids: {Humanoid}, duration: number)
    stopId += 1
    local myId = stopId
    local tracks = {}
    for _, hum in humanoids do
        local animator = hum:FindFirstChildOfClass("Animator")
        if animator then
            for _, track in animator:GetPlayingAnimationTracks() do
                track:AdjustSpeed(0)
                table.insert(tracks, track)
            end
        end
    end
    task.delay(duration, function()
        if myId ~= stopId then return end -- a newer hit-stop owns the restore
        for _, track in tracks do
            if track.IsPlaying then track:AdjustSpeed(1) end
        end
    end)
end
```

### Pop, flash and burst

```lua
local TweenService = game:GetService("TweenService")

local function pop(gui: GuiObject) -- a UIScale child works for any GuiObject
    local scale = gui:FindFirstChildOfClass("UIScale") or Instance.new("UIScale", gui)
    scale.Scale = 1.3
    TweenService:Create(scale, TweenInfo.new(0.18, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Scale = 1}):Play()
end

local function flash(model: Model)
    local h = Instance.new("Highlight")
    h.FillColor, h.FillTransparency, h.OutlineTransparency = Color3.new(1, 1, 1), 0.2, 1
    h.Parent = model
    local tween = TweenService:Create(h, TweenInfo.new(0.12), {FillTransparency = 1})
    tween.Completed:Once(function() h:Destroy() end)
    tween:Play()
end

local function burst(emitter: ParticleEmitter, count: number) emitter:Emit(count) end
```

Set `emitter.Enabled = false` in Studio so it only fires on `:Emit`.

## Gotchas

- **Shaking the character or a Part** desyncs collision and aim. Offset the camera or `Humanoid.CameraOffset`.
- **Random offset per frame buzzes.** Use summed sines or `math.noise` under a decaying trauma value.
- **Overlapping hit-stops** restore too early unless only the newest call restores (the `stopId` check).
- **Unanchored physics keeps running** during an animation freeze. For a visible freeze on the victim, also zero its velocity briefly on the machine that owns it.
- **Retriggered tweens** fight each other. Cancel the old tween (`tween:Cancel()`) before starting one on the same property.
- **Tween on a destroyed Instance**: check `Parent` before touching it in `Completed`.
- **Knockback from the server** on a client-owned character is unreliable. Apply the impulse where the character is network-owned (the client) after the server validates the hit, or take ownership of non-player parts with `SetNetworkOwner`.
- **Flashing:** keep bright full-screen flashes under three per second and provide a reduce-flashing option that swaps them for a tint.
- **Over-juicing** footsteps and pickups hides real impacts and causes motion sickness.

## Related skills

`camera-systems` (owns follow and framing), `audio-design` (the sound layer), `physics-tuning`
(knockback forces), `roblox-networking` (the event that triggers feedback), `roblox-characters`
(Animator and tracks).
