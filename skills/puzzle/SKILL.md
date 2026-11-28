---
name: puzzle
description: >
  Puzzle games in Roblox: grid state in tables separate from visuals, deterministic move rules, undo
  stacks, level data in ModuleScripts, win checks, hints, solvability tests and 3D or UI rendering.
  Use for sokoban, match-3, sliding, logic or physics-light puzzle rooms.
---

# Puzzle games in Roblox Studio

Keep the **rules in pure data** (a table), and render it with Parts or UI. Pure logic is testable
without Play mode.

## Workflow

1. **Model the state** as a table (`grid[y][x]`) or flat array plus a small player/cursor state.
2. **Write one `applyMove(state, move) -> newState`** that is deterministic and does not touch Instances.
3. **Render from state:** a `render(state)` function that creates/updates Parts or GuiObjects; animate transitions with `TweenService`.
4. **Undo:** push a copy of the state (or the move and its inverse) on every move.
5. **Levels as data** in ModuleScripts (`ascii` strings or arrays); a loader parses them.
6. **Win check** after every move on the server (if scoring or rewards exist): the client sends moves, the server replays them (`roblox-networking`).
7. **Hints:** a BFS/A* solver offline or at runtime for small boards.
8. **Verify** with a script that solves every shipped level (BFS) and asserts solvable; run it in the command bar or a test place.

## Patterns

### Pure move function (sokoban-style)

```lua
local DIRS = { up = Vector2.new(0, -1), down = Vector2.new(0, 1), left = Vector2.new(-1, 0), right = Vector2.new(1, 0) }

local function applyMove(state, dir: string)
    local d = DIRS[dir]
    local new = { grid = deepCopy(state.grid), player = state.player }
    local p = state.player + d
    local cell = new.grid[p.Y][p.X]
    if cell == "#" then return state end
    if cell == "B" then
        local b = p + d
        if new.grid[b.Y][b.X] ~= "." then return state end
        new.grid[b.Y][b.X], new.grid[p.Y][p.X] = "B", "."
    end
    new.player = p
    return new
end
```

### Undo stack

```lua
local history = {}
local function move(dir)
    local new = applyMove(state, dir)
    if new ~= state then table.insert(history, state); state = new; render(state) end
end
local function undo()
    local prev = table.remove(history)
    if prev then state = prev; render(state) end
end
```

### Level from text

```lua
local level = {
    "#####",
    "#P.B#",
    "#..T#",
    "#####",
}
```

## Gotchas

- **Logic in Part touch events** is nondeterministic and untestable; drive from state.
- **Mutating shared state** breaks undo; copy or use immutable updates.
- **Trusting client win claims** gives free rewards; replay moves on the server.
- **Unsolvable generated levels** frustrate; verify solvability by BFS before accepting a seed.
- **Rendering every frame** wastes work; render on state change.
- **Large boards as Instances** cost performance; use a few meshes, `EditableImage`, or UI for big grids.
- **Input on touch** needs tap/swipe alternatives to keys.
- **Progress saving**: store the highest level and best move counts (`save-systems`), not the whole state.

## Related skills

`card-game`, `roblox-ui`, `save-systems`, `game-feel`, `procedural-gen`, `game-ui-ux`.
