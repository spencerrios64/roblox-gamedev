---
name: camera-systems
description: >
  Roblox camera control: Workspace.CurrentCamera, CameraType Custom vs Scriptable, CameraSubject,
  BindToRenderStep priorities, zoom limits, FieldOfView, cutscenes with TweenService, occlusion and
  restoring control after a cutscene. Use for custom cameras, over-the-shoulder, top-down, fixed
  angle or cutscenes. Not for shake or punch effects (`game-feel`) or input binding (`input-systems`).
---

# Camera systems in Roblox Studio

The camera is **client-only**. Server scripts cannot move it; the server sends a RemoteEvent and a
LocalScript changes the camera.

## Workflow

1. **Pick the least invasive option.** Many games need only properties on `Player`
   (`CameraMode`, `CameraMinZoomDistance`, `CameraMaxZoomDistance`, `DevCameraOcclusionMode`) and
   `Humanoid.CameraOffset`. Use these before writing a camera.
2. **Need a custom view?** Set `camera.CameraType = Enum.CameraType.Scriptable` and update
   `camera.CFrame` every frame in `RunService:BindToRenderStep` at
   `Enum.RenderPriority.Camera.Value + 1`.
3. **Hand control back** with `CameraType = Custom` and `CameraSubject = humanoid`.
4. **Re-apply on respawn.** Character reset can restore `CameraSubject`; listen to `CharacterAdded`.
5. **Test** on touch and gamepad emulators in Studio (Test tab device emulator), and at zoom 0.5 if
   your game allows first person.

## Patterns

### Fixed top-down follow (smooth, frame-rate independent)

```lua
local RunService = game:GetService("RunService")
local Players = game:GetService("Players")
local camera = workspace.CurrentCamera
local player = Players.LocalPlayer

local HEIGHT, BACK, SHARPNESS = 40, 20, 8
camera.CameraType = Enum.CameraType.Scriptable
camera.FieldOfView = 50

RunService:BindToRenderStep("TopDownCamera", Enum.RenderPriority.Camera.Value + 1, function(dt)
    local root = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if not root then return end
    local target = root.Position + Vector3.new(0, HEIGHT, BACK)
    local alpha = 1 - math.exp(-SHARPNESS * dt)      -- same feel at 30 and 240 fps
    local pos = camera.CFrame.Position:Lerp(target, alpha)
    camera.CFrame = CFrame.lookAt(pos, root.Position)
end)
```

### Cutscene and restore

```lua
local TweenService = game:GetService("TweenService")

local function playShot(camera: Camera, toCFrame: CFrame, seconds: number)
    camera.CameraType = Enum.CameraType.Scriptable
    local tween = TweenService:Create(camera, TweenInfo.new(seconds, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {CFrame = toCFrame})
    tween:Play()
    tween.Completed:Wait()
end

local function restore(camera: Camera, humanoid: Humanoid)
    camera.CameraSubject = humanoid
    camera.CameraType = Enum.CameraType.Custom
end
```

Allow skipping: bind an action (`input-systems`) that cancels the tween and calls `restore`.

### Wall occlusion for a custom third-person camera

```lua
local params = RaycastParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = {player.Character}

local function clipDistance(focus: Vector3, desired: Vector3): Vector3
    local hit = workspace:Raycast(focus, desired - focus, params)
    return hit and (hit.Position + hit.Normal * 0.5) or desired
end
```

## Gotchas

- **Wrong render priority** makes the camera jitter or get overwritten by the default camera script. Use `Camera.Value + 1`, and `UnbindFromRenderStep` when you stop.
- **Setting `CFrame` while `CameraType` is `Custom`** is overwritten the next frame.
- **`workspace.CurrentCamera` can be replaced.** Re-fetch it on `workspace:GetPropertyChangedSignal("CurrentCamera")` for long-running scripts.
- **Frame-rate dependent lerp** (`lerp(a, b, 0.1)`) feels different at 30 and 144 fps; use `1 - exp(-k*dt)`.
- **Camera inside walls**: raycast from the focus point and pull the camera in, or use `DevCameraOcclusionMode = Invisicam` for built-in behavior.
- **Streaming**: with `StreamingEnabled`, cutscene locations far from the character may not be loaded; call `player:RequestStreamAroundAsync(position)` first.
- **Mobile**: do not put camera drag on the thumbstick area; use the right half of the screen for look.
- **First person** (zoom 0.5) can show the character's own parts; check `LocalTransparencyModifier` for custom rigs.
- **A cutscene without restore** strands the player after an error; wrap in `pcall` and always restore.

## Related skills

`game-feel` (shake writes an offset on top), `input-systems`, `roblox-characters` (respawn lifecycle), `level-design`, `roblox-ui`.
