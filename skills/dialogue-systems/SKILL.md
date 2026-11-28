---
name: dialogue-systems
description: >
  NPC dialogue and quest conversations in Roblox: ProximityPrompt triggers, dialogue data as
  ModuleScript graphs, typewriter text with MaxVisibleGraphemes, choices, conditions, server-held
  state and localization. Use when building NPC talk, branching conversations or cutscene captions.
  Not for chat filtering of player text beyond the basics (see Gotchas).
---

# Dialogue systems in Roblox Studio

Dialogue is **client UI over server-held state**: the server owns flags and quest progress; the client
renders text and sends the chosen option id.

## Workflow

1. **Trigger** with a `ProximityPrompt` on the NPC (`ActionText = "Talk"`, `MaxActivationDistance`, `RequiresLineOfSight`).
2. **Write dialogue as data** in a ModuleScript: nodes with `speaker`, `text`, `next` or `choices`, and optional `condition`/`action` names.
3. **Run it on the client** with a UI (`roblox-ui`): name label, text label, choice buttons. Lock movement or camera if the design needs it (`camera-systems`).
4. **Ask the server** for the current node/condition result and send chosen **option ids** (never text) to it.
5. **Apply actions on the server** (give quest, give item, set flag) and save progress (`save-systems`).
6. **Localize** with a `LocalizationTable` and `LocalizationService`/`TranslationService`; keep strings out of code.
7. **Test** skip, close mid-dialogue, leaving range, and two players talking to one NPC.

## Patterns

### Dialogue data

```lua
-- ReplicatedStorage/Dialogue/Blacksmith (ModuleScript)
return {
    start = "greet",
    nodes = {
        greet = { speaker = "Blacksmith", text = "Need a sword?", choices = {
            { id = "yes",  text = "Show me.", next = "shop" },
            { id = "quest", text = "Any work?", next = "quest1", condition = "QuestNotStarted" },
            { id = "bye",  text = "Bye." },           -- no next: ends
        }},
        shop   = { speaker = "Blacksmith", text = "Take a look.", action = "OpenShop" },
        quest1 = { speaker = "Blacksmith", text = "Bring me 5 ore.", action = "StartQuestOre" },
    },
}
```

### Typewriter

```lua
local function typewrite(label: TextLabel, text: string, charsPerSecond: number, skip: () -> boolean)
    label.Text = text
    label.MaxVisibleGraphemes = 0
    local total = utf8.len(text) or #text
    for i = 1, total do
        if skip() then label.MaxVisibleGraphemes = total; return end
        label.MaxVisibleGraphemes = i
        task.wait(1 / charsPerSecond)
    end
end
```

Set `label.RichText = true` for emphasis; `MaxVisibleGraphemes` counts visible graphemes, not tags.

## Gotchas

- **Choice by text** is spoofable and breaks localization; send ids.
- **Client-side conditions** (quest done?) can be faked; the server decides what the client may see and what actions apply.
- **Text typed by players** (names, custom messages) must go through `TextService:FilterStringAsync`/`TextChatService` filtering before display to others. Dialogue you author needs no filtering.
- **`wait`-based typewriter** drifts and ignores skip; use `task.wait` with a skip check.
- **Prompt stays active** after the conversation starts; disable it (`prompt.Enabled = false`) until done.
- **Player walks away** mid-dialogue: close on distance or `ProximityPrompt.PromptHidden`.
- **Long text overflow**: `TextScaled` plus constraints, or page long lines.
- **Branching without a graph check** produces dead ends; add a simple validator that every `next` exists and every path can end.
- **Localization after the fact** is painful; use keys from the start.

## Related skills

`roblox-ui`, `game-ui-ux`, `camera-systems`, `rpg`, `save-systems`, `visual-novel`.
