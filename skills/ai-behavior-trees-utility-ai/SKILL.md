---
name: ai-behavior-trees-utility-ai
description: >
  Implements behavior trees and utility AI in Luau ModuleScripts for Roblox NPCs: Sequence,
  Selector, decorators, blackboards, scored actions with response curves, tick budgeting and
  debugging. Use when state machines get tangled or enemies need richer decisions. For movement and
  perception primitives use `game-ai`.
---

# Behavior trees and utility AI in Luau

Roblox has no built-in behavior-tree library; write a small one as a ModuleScript on the **server**.
Leaves call into `game-ai` (pathfinding, perception) and `roblox-characters` (animations, damage).

## Workflow

1. **Start with a state machine.** Move to a tree only when transitions explode.
2. **Define node results:** `"Success" | "Failure" | "Running"`.
3. **Build the core nodes** (below), then compose tree data per enemy type in separate modules.
4. **Share a blackboard** table per NPC for target, last-seen position, cooldown times.
5. **Tick on a budget** (0.1-0.3 s per NPC with jitter); `Running` nodes resume where they left off.
6. **Choose utility AI** when many actions compete by degree ("how much do I want to heal?") rather than priority order.
7. **Debug:** show the current node name in a `BillboardGui` or an Attribute on the NPC (`npc:SetAttribute("AI", name)`), and visualize in the Explorer.

## Patterns

### Core nodes

```lua
--!strict
export type Result = "Success" | "Failure" | "Running"
export type Node = (bb: {[string]: any}) -> Result

local BT = {}

function BT.sequence(children: {Node}): Node
    local i = 1
    return function(bb)
        while i <= #children do
            local r = children[i](bb)
            if r == "Running" then return r end
            if r == "Failure" then i = 1; return r end
            i += 1
        end
        i = 1
        return "Success"
    end
end

function BT.selector(children: {Node}): Node
    return function(bb)
        for _, child in children do
            local r = child(bb)
            if r ~= "Failure" then return r end
        end
        return "Failure"
    end
end

function BT.cooldown(seconds: number, child: Node): Node
    local last = -math.huge
    return function(bb)
        if os.clock() - last < seconds then return "Failure" end
        local r = child(bb)
        if r == "Success" then last = os.clock() end
        return r
    end
end

return BT
```

### Example tree

```lua
local tree = BT.selector({
    BT.sequence({ hasTarget, inAttackRange, BT.cooldown(1.2, attack) }),
    BT.sequence({ hasTarget, chaseTarget }),
    patrol,
})
-- every tick: tree(blackboard)
```

### Utility scoring

```lua
local actions = {
    { name = "Heal",   score = function(bb) return (1 - bb.health / bb.maxHealth) ^ 2 end },
    { name = "Attack", score = function(bb) return bb.targetVisible and 0.7 or 0 end },
    { name = "Flee",   score = function(bb) return bb.health / bb.maxHealth < 0.2 and 0.9 or 0 end },
}
local function pick(bb)
    local best, bestScore = nil, 0
    for _, a in actions do
        local s = a.score(bb)
        if s > bestScore then best, bestScore = a, s end
    end
    return best
end
```

Add a small commitment bonus to the current action so scores do not flicker between choices.

## Gotchas

- **Re-evaluating from the root every tick** loses `Running` state; keep indices or use reactive selectors deliberately.
- **Leaf nodes that yield** (`task.wait`, `ComputeAsync`) stall the whole tick; spawn work and return `Running`.
- **Shared node state** (the `i` above is per closure) must not be shared across NPC instances; build a tree per NPC or keep state on the blackboard.
- **Utility ping-pong**: two close scores flip every tick; add hysteresis.
- **Hidden decisions** are undebuggable; always expose the active node.
- **Cost**: hundreds of trees ticking every frame; budget and stagger them.
- **Tuning by feel only**: log decisions during a Play session and read them back.

## Related skills

`game-ai`, `roblox-luau` (modules, types), `performance-optimization`, `fps-shooter`, `roguelike`.
