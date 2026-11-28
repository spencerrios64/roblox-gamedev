---
name: card-game
description: >
  Card and board-style games in Roblox: deck and hand data, seeded shuffles, hidden information kept
  on the server, turn state machines, validated actions, card UI with drag and tweens, and matchmaking
  via reserved servers. Use when building CCGs, poker-style or turn-based tabletop games.
---

# Card game in Roblox Studio

The server holds the **true game state**; each client receives only what that player may see. Never
replicate an opponent's hand or the deck order.

## Workflow

1. **Card data:** a ModuleScript of definitions `{id, name, cost, type, effect}`; decks are arrays of ids.
2. **Match state (server):** `{players, decks, hands, board, turn, phase}` in a table; no Instances needed.
3. **Shuffle** with Fisher-Yates using a seeded `Random` (log the seed for reproducible bugs).
4. **Turn state machine:** `Start -> Main -> Combat -> End`, each phase listing allowed actions.
5. **Actions via remotes:** `PlayCard(handIndex, targetId)`, `EndTurn`; the server validates turn owner, phase, cost, target legality, then applies effects and sends results.
6. **Per-player views:** a function `viewFor(player)` builds a table with their hand, public board and opponent counts; send on change.
7. **UI:** cards as `Frame`/`ImageButton`; hand via `UIListLayout` or manual fan; drag with `InputBegan/Changed`; animate with `TweenService` (`roblox-ui`, `game-feel`).
8. **Matchmaking:** `TeleportService:ReserveServer` or `MessagingService` queues for private matches.
9. **Test** with two clients, illegal plays, disconnects mid-turn and turn timers.

## Patterns

### Shuffle

```lua
local function shuffle(list: {any}, rng: Random)
    for i = #list, 2, -1 do
        local j = rng:NextInteger(1, i)
        list[i], list[j] = list[j], list[i]
    end
end
```

### Validated play

```lua
playCard.OnServerEvent:Connect(function(player: Player, handIndex: unknown, targetId: unknown)
    local match = matchOf(player)
    if not match or match.turn ~= player or match.phase ~= "Main" then return end
    if typeof(handIndex) ~= "number" or handIndex % 1 ~= 0 then return end
    local hand = match.hands[player]
    local cardId = hand[handIndex]
    local def = cardId and Cards[cardId]
    if not def or def.cost > match.mana[player] then return end
    if not legalTarget(match, player, def, targetId) then return end
    table.remove(hand, handIndex)
    match.mana[player] -= def.cost
    resolve(match, player, def, targetId)
    broadcast(match)
end)
```

## Gotchas

- **Replicating the whole match table** leaks hidden cards; send per-player views.
- **Index-based actions** break when the hand changes between send and receive; include a state version number and reject stale actions.
- **Client-side shuffle or draw** is exploitable; do it on the server.
- **Disconnects** stall matches; add a turn timer and auto-forfeit.
- **Effect ordering bugs** (triggers, death) need a queue/stack; resolve one effect at a time.
- **Card art** loads slowly; preload (`create-game-assets`).
- **Hover/drag on touch** differs; provide tap-to-select.
- **Saving decks**: validate deck rules on save and again at match start.

## Related skills

`roblox-networking`, `roblox-ui`, `save-systems`, `game-feel`, `puzzle`.
