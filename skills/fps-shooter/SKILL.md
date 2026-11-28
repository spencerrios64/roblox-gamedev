---
name: fps-shooter
description: >
  First- and third-person shooters in Roblox: server-validated hitscan with Workspace:Raycast,
  client-side tracers and recoil, ammo and fire-rate rules, headshots, projectiles and basic lag
  tolerance. Use when building guns, tools and PvP or PvE combat. For remote validation details use
  `roblox-networking`; for raycast API use `roblox-physics`.
---

# FPS / shooter in Roblox Studio

The client feels instant; the server decides. Show cosmetic tracers immediately, apply damage only
after the server checks the shot.

## Workflow

1. **Weapon data** in a shared ModuleScript: damage, fire rate, magazine, reload time, range, spread, headshot multiplier.
2. **Client:** on input (`input-systems`), compute aim origin and direction from the camera, play recoil, muzzle flash and a tracer locally, then `FireServer(direction)` (and a client timestamp if you use lag compensation).
3. **Server:** validate the player (alive, has weapon, ammo > 0, fire rate respected, direction is a unit vector), raycast from the character's head/root, apply damage with `Humanoid:TakeDamage`.
4. **Replicate cosmetics** to other clients with a lightweight event (origin, hit position), not damage values.
5. **Reload and ammo** state lives on the server; the client displays it.
6. **Test with 2+ clients** and artificial latency (Studio network emulation).

## Patterns

### Server hitscan

```lua
local RAY_LENGTH = 300
shootRemote.OnServerEvent:Connect(function(player: Player, direction: unknown)
    if typeof(direction) ~= "Vector3" or math.abs(direction.Magnitude - 1) > 0.05 then return end
    local char = player.Character
    local root = char and char:FindFirstChild("Head")
    local state = weaponState[player]
    if not root or not state or state.ammo <= 0 then return end
    local now = os.clock()
    if now - state.lastShot < state.cfg.fireInterval * 0.9 then return end -- small tolerance for jitter
    state.lastShot, state.ammo = now, state.ammo - 1

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { char }
    local result = workspace:Raycast(root.Position, direction.Unit * RAY_LENGTH, params)
    if not result then return end
    local victim = result.Instance:FindFirstAncestorOfClass("Model")
    local hum = victim and victim:FindFirstChildOfClass("Humanoid")
    if hum and hum.Health > 0 then
        local mult = result.Instance.Name == "Head" and state.cfg.headshot or 1
        hum:TakeDamage(state.cfg.damage * mult)
    end
end)
```

### Client recoil and tracer

```lua
-- recoil: nudge camera rotation up and slightly sideways, recover with a spring (see game-feel)
-- tracer: a thin anchored Part from muzzle to hit point, Debris:AddItem(part, 0.05)
```

### Slow projectiles

For grenades and rockets, step a projectile on the server in `Heartbeat` with raycasts between steps
(or a cast of the last position to the next), so it never tunnels.

## Gotchas

- **Trusting a client-sent hit** ("I hit player X") is the most common exploit; the server raycasts.
- **No fire-rate check** allows auto-clickers; validate on the server.
- **Raycasting from the client's claimed origin** lets exploiters shoot from anywhere; use the character's server position.
- **Direction not normalized** scales ray length; validate and `.Unit` it.
- **Self-hits**: exclude the shooter's character.
- **Lag**: at 100+ ms the target has moved; accept small tolerance, or keep a short history of positions and test against the position at the shooter's timestamp (cap the rewind).
- **Rig parts for headshots**: `Head` name differs on custom rigs; tag hitboxes.
- **Visible-only tracers** can desync from true hits; draw to the server's confirmed hit when possible.
- **Friendly fire and team damage** need `Team` checks on the server.

## Related skills

`roblox-networking`, `roblox-physics`, `input-systems`, `camera-systems`, `game-feel`, `roblox-characters`.
