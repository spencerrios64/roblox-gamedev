---
name: visual-novel
description: >
  Visual novels and story games in Roblox: ScreenGui scene playback, background and sprite
  ImageLabels with tween transitions, typewriter text, branching choices, script data in
  ModuleScripts, flags saved per player and localization. Use for narrative, dating-sim or
  interactive-fiction experiences. For NPC talk in a 3D world use `dialogue-systems`.
---

# Visual novel in Roblox Studio

The game is a **client UI player** over a **script**: a list of commands. The server only stores
flags and progress.

## Workflow

1. **Script format:** a ModuleScript of commands: `bg`, `show`, `hide`, `say`, `choice`, `jump`, `set`, `sfx`, `music`, `wait`.
2. **UI:** a `ScreenGui` with background `ImageLabel`, character `ImageLabel`s (left/center/right), a text box and a name label, and choice buttons (`roblox-ui`, `game-ui-ux`).
3. **Interpreter (client):** a loop over commands with a program counter; `say` runs the typewriter and waits for click/tap/Space/gamepad A.
4. **Choices:** show buttons; on selection `set` a flag and `jump` to a label. Send flags to the server on change or scene end.
5. **Save:** the server stores `scene`, `line`, `flags` and read-history per player (`save-systems`); the client resumes from there.
6. **Convenience:** auto-advance, skip read text, backlog, and settings (text speed, volume).
7. **Localize:** keep text keys in `LocalizationTable` or a language table module.
8. **Validate** script data (every `jump` label exists) with a small checker.

## Patterns

### Script data

```lua
return {
    start = {
        { "bg", "rbxassetid://0" },
        { "show", "Aki", "happy", "left" },
        { "say", "Aki", "You came!" },
        { "choice", { { "Of course.", "warm" }, { "Barely.", "cold" } } },
    },
    warm = { { "say", "Aki", "I'm glad." }, { "set", "affection", 1 }, { "jump", "next" } },
    cold = { { "say", "Aki", "...Right." }, { "jump", "next" } },
    next = { { "say", "Aki", "Shall we go?" } },        -- every jump target must exist
}
```

### Interpreter core

```lua
local function run(script, label: string)
    local pc = 1
    while true do
        local block = script[label]
        assert(block, "missing label: " .. tostring(label))   -- fail loudly, not "index nil"
        local cmd = block[pc]
        if not cmd then return end
        local op = cmd[1]
        if op == "say" then
            nameLabel.Text = cmd[2]
            typewrite(textLabel, cmd[3], 40, skipRequested)
            waitForAdvance()
        elseif op == "choice" then
            local picked = showChoices(cmd[2]) -- returns the label
            label, pc = picked, 0
        elseif op == "jump" then
            label, pc = cmd[2], 0
        elseif op == "set" then
            flags[cmd[2]] = cmd[3]
        end
        pc += 1
    end
end
```

### Fade a sprite

```lua
TweenService:Create(sprite, TweenInfo.new(0.3), { ImageTransparency = 0 }):Play()
```

## Gotchas

- **Uploading many large sprites**: respect size limits, reuse expression layers, and `PreloadAsync` a scene's assets (`create-game-assets`).
- **Client-only saves** lose progress; flag changes must reach the server.
- **Text typed by players** (name entry) must be filtered via the text-filtering API before display to others.
- **Advance input on touch**: tap anywhere; do not require a keyboard.
- **Long scenes without save points** frustrate; autosave at labels.
- **Blocking waits without skip** make replays painful; always allow skip for read text.
- **Choice labels** missing at runtime crash the interpreter; validate at build time.
- **`ResetOnSpawn = true`** on the ScreenGui resets the UI; set it to `false`.

## Related skills

`dialogue-systems`, `roblox-ui`, `game-ui-ux`, `save-systems`, `audio-design`, `create-game-assets`.
