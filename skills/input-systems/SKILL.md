---
name: input-systems
description: >
  Roblox input: ContextActionService actions, UserInputService events, touch buttons, gamepad
  thumbsticks, rebinding, input buffering and coyote time, and sending intents to the server. Use
  when binding keys, supporting mobile and console, or fixing input that is ignored or fires while
  typing in chat. Not for camera (`camera-systems`) or remote validation (`roblox-networking`).
---

# Input systems in Roblox Studio

Input is **client-only** (LocalScripts, or a `Script` with `RunContext = Client`). The client sends an
*intent* ("attack", "use item 3") to the server by RemoteEvent; the server validates it.

## Workflow

1. **Name every game action** (`Attack`, `Dodge`, `Interact`), not keys. Bind actions to inputs.
2. **Use `ContextActionService:BindAction`** for gameplay actions. It gives priority/sinking, touch
   buttons and contextual unbinding for free. Use `UserInputService` for passive state.
3. **Support all three families**: keyboard/mouse, gamepad, touch. Check `UserInputService.TouchEnabled`,
   `.GamepadEnabled`, `.KeyboardEnabled` and `LastInputTypeChanged` to switch prompts and icons.
4. **Respect `gameProcessedEvent`** so typing in chat or a TextBox does not trigger actions.
5. **Buffer and forgive** (see below) for responsive jumps and combat.
6. **Test** keyboard in Studio, touch with the device emulator, gamepad with a connected controller.

## Patterns

### Bound action with a touch button

```lua
local ContextActionService = game:GetService("ContextActionService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local attackRemote = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("Attack")

local function onAttack(actionName: string, state: Enum.UserInputState, input: InputObject)
    if state ~= Enum.UserInputState.Begin then
        return Enum.ContextActionResult.Pass
    end
    attackRemote:FireServer()          -- intent only; server checks cooldown and range
    return Enum.ContextActionResult.Sink
end

ContextActionService:BindAction("Attack", onAttack, true, Enum.UserInputType.MouseButton1, Enum.KeyCode.ButtonR2)
ContextActionService:SetTitle("Attack", "Hit")
ContextActionService:SetPosition("Attack", UDim2.fromScale(0.75, 0.55))
-- ContextActionService:UnbindAction("Attack") when the action stops being valid (menu open, stunned)
```

### Movement vector (all devices)

```lua
-- Merged from keyboard, thumbstick and touch; world-space, zero when idle.
local direction: Vector3 = humanoid.MoveDirection
```

Prefer this to reading WASD yourself. `require(PlayerScripts.PlayerModule):GetControls():GetMoveVector()`
also exists, but `PlayerModule` was **absent from `PlayerScripts`** in a Studio test session (only
`RbxCharacterSounds` was present), so do not depend on it without a timeout and a fallback.

### Jump buffer and coyote time

```lua
local UserInputService = game:GetService("UserInputService")
local BUFFER, COYOTE = 0.12, 0.10
local lastGrounded, lastJumpPress = 0, -1

humanoid.StateChanged:Connect(function(_, new)
    if new == Enum.HumanoidStateType.Landed or new == Enum.HumanoidStateType.Running then
        lastGrounded = os.clock()
        if os.clock() - lastJumpPress <= BUFFER then
            humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

UserInputService.JumpRequest:Connect(function()
    lastJumpPress = os.clock()
    local airborne = humanoid.FloorMaterial == Enum.Material.Air
    if airborne and os.clock() - lastGrounded <= COYOTE then
        humanoid:ChangeState(Enum.HumanoidStateType.Jumping) -- forgiven late jump
    end
end)
```

### Rebinding

Store `{Attack = "MouseButton1"}` as strings in a settings table (`roblox-datastores`), rebuild bindings
with `UnbindAction` then `BindAction`, and show names with `UserInputService:GetStringForKeyCode(keyCode)`.

## Gotchas

- **Ignoring `gameProcessedEvent`**: with `UserInputService.InputBegan`, return early when it is `true`.
- **Binding on the server** does nothing; input events never fire in a server `Script`.
- **Trusting the client's intent**: cooldowns, ammo and range live on the server; the client only requests.
- **Touch players have no keyboard**: any action without a button or on-screen control is unreachable on mobile.
- **Gamepad codes**: `Enum.KeyCode.ButtonA` etc.; thumbsticks are `Thumbstick1/2` with `InputObject.Position`.
- **Action not unbound** after a menu opens keeps firing behind it. Unbind, or use `BindActionAtPriority` with a higher priority.
- **MouseBehavior / mouse lock** can reset on respawn; re-apply on `CharacterAdded`.
- **`Humanoid:ChangeState(Jumping)` while stunned** bypasses your own rules; gate by your own state first.
- **Jump buffer window is measured to the `Landed` state**, not to first contact. In a Studio test a
  press 0.23 s before `Landed` was not buffered with `BUFFER = 0.12`, while a press right at touchdown
  was; raise `BUFFER` to 0.15-0.2 if early presses should count.
- **Per-frame polling** (`IsKeyDown` in a loop) wastes time and misses presses; use events or `BindAction`.

## Related skills

`roblox-networking` (intent validation), `roblox-ui` (buttons, gamepad selection), `camera-systems`, `platformer`, `game-feel`.
