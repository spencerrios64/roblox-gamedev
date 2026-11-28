---
name: physics-tuning
description: >
  Tunes Roblox physics feel: Workspace.Gravity, Humanoid jump and walk numbers, CustomPhysicalProperties,
  constraints (LinearVelocity, VectorForce, AlignPosition), collision groups, tunnelling and network
  ownership. Use when jumps are floaty, objects jitter, fast projectiles pass through walls or
  vehicles feel wrong. Not for raycast API details (`roblox-physics`) or character rigs (`roblox-characters`).
---

# Physics tuning in Roblox Studio

Roblox simulates physics on the server and on whichever client **owns** a part (network ownership).
Feel problems are usually numbers (gravity, jump, friction) or ownership, not code.

## Workflow

1. **Measure first.** Print `workspace.Gravity` (default 196.2 studs/s²), `humanoid.JumpHeight`
   (default 7.2) or `JumpPower` (50), `WalkSpeed` (16). Change one number at a time.
2. **Derive jump numbers.** Rise height = v²/(2g). With JumpPower 50 and g 196.2: about 6.4 studs rise,
   about 0.51 s airtime, about 8 studs of horizontal reach at WalkSpeed 16. Keep level gaps under about
   70 % of that (`level-design`).
3. **Move unanchored parts with constraints** (`LinearVelocity`, `AlignPosition`, `VectorForce`), not by
   setting `CFrame` every frame, which fights the simulation.
4. **Set ownership deliberately** for NPCs and hazards: `part:SetNetworkOwner(nil)` puts the part on the server.
5. **Use collision groups** instead of `CanCollide` hacks.
6. **Test with two clients** (`Test > Clients and Servers`); ownership problems only show there.

## Patterns

### Floaty vs heavy jump

```lua
humanoid.UseJumpPower = false
humanoid.JumpHeight = 7.2           -- default
-- heavier feel: raise gravity, then raise JumpHeight to keep the same reach
workspace.Gravity = 260
humanoid.JumpHeight = 8.5
```

Gravity is global, so it also changes thrown objects and vehicles. For per-object gravity, set
`CustomPhysicalProperties` density and add a `VectorForce` at the center of mass.

### Friction and bounce

```lua
part.CustomPhysicalProperties = PhysicalProperties.new(
    0.7, -- density
    0.3, -- friction
    0.5, -- elasticity (bounce)
    1,   -- frictionWeight
    1    -- elasticityWeight
)
```

### Collision groups

```lua
local PhysicsService = game:GetService("PhysicsService")
PhysicsService:RegisterCollisionGroup("Players")
PhysicsService:RegisterCollisionGroup("Projectiles")
PhysicsService:CollisionGroupSetCollidable("Players", "Players", false)   -- no player body-blocking
PhysicsService:CollisionGroupSetCollidable("Projectiles", "Players", false)
part.CollisionGroup = "Projectiles"
```

Register once, on the server, at start. Set `CollisionGroup` on every BasePart of a model.

### Fast projectile without tunnelling

Fast parts can skip thin walls. Move the projectile in `Heartbeat` and raycast from the last position
to the next each step (`roblox-physics`) instead of relying on `Touched`.

## Gotchas

- **Jitter on vehicles or NPCs** usually means ownership flipping between client and server; pin it with `SetNetworkOwner`.
- **`Touched` is unreliable** for fast or anchored movers; use raycasts or `GetPartBoundsInBox`.
- **`Anchored` parts** ignore forces and constraints.
- **Extreme mass** breaks constraints; keep assembly mass moderate and scale `MaxForce` to it.
- **`BodyVelocity` / `BodyForce` are deprecated**: use `LinearVelocity`, `VectorForce`, `AlignPosition`, `AlignOrientation`.
- **Physics is not deterministic** across machines; never decide scores or kills from it without server confirmation.
- **Per-frame manual velocity changes** are frame-rate dependent unless scaled by `dt`.
- **Do not "fix" feel with `PhysicsSteppingMethod`**; it rarely needs changing.
- **Turn off `CanCollide` and `CanQuery`** on decorative parts to save simulation and query cost.

## Related skills

`roblox-physics` (raycast and constraint APIs), `platformer`, `game-feel`, `level-design`, `performance-optimization`.
