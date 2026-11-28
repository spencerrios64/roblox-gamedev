# roblox-gamedev

Agent Skills for building Roblox experiences in Roblox Studio: a router plus 34 skills covering
Luau, networking, DataStores, UI, characters, physics, economy design, Studio workflow, game
design disciplines and genres.

Derived from [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
(Apache-2.0). See `NOTICE`.

## Install (Claude Code)

```
claude plugin marketplace add spencerrios64/roblox-gamedev
claude plugin install roblox@roblox-gamedev
```

## Layout

- `router/`: picks the right skills for a Roblox request.
- `skills/roblox-*`: Luau, networking, datastores, ui, characters, physics, simulator economy, Studio workflow.
- `skills/*`: Roblox-native design skills (game feel, camera, input, level design, AI, genres, ...).

## Testing status

All 94 Luau code blocks compile, and each was executed in Roblox Studio (Play mode, real
server and client) with small asserts, including the DataStore blocks against the real service
using throwaway stores. The economy skill's own tests pass (13/0).

Not tested: more than one client, real teleports between places, `MarketplaceService`
purchases, `BindToClose` at a real server shutdown, real keyboard/touch/gamepad input, and
game-feel or balance tuning. Treat numbers such as budgets and rate limits as starting points
and re-check them against the Creator Hub.
