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

## Skills

### Router

| Skill | What it does and when it triggers |
|---|---|
| `router` | Routes any Roblox Studio request to the right skills: Luau scripting, remotes and server authority, DataStores, UI, characters, physics, simulator/tycoon economy, Studio editing, plus genre and design skills. Use at the start of any Roblox game task, or when unsure which roblox-gamedev skill fits. |

### Roblox platform

| Skill | What it does and when it triggers |
|---|---|
| `roblox-luau` | Roblox Luau scripting and code structure: services, Instances, Script vs LocalScript vs ModuleScript, the task library and typed Luau, with selene and luau-lsp checks. Use when a LocalScript does not run, a client gets nil after joining or wait() needs replacing. Not for remotes (`roblox-networking`), saving (`roblox-datastores`) or live-place edits (`roblox-studio-workflow`). |
| `roblox-networking` | Roblox client-server networking and anti-exploit: RemoteEvent and RemoteFunction contracts, server authority, rate limits, hit validation and replication. Use when a remote trusts the client, exploiters spam remotes or gain items, or hits register wrongly. Not for Luau basics (`roblox-luau`), saving (`roblox-datastores`) or force and raycast APIs (`roblox-physics`). |
| `roblox-datastores` | Roblox DataStoreService persistence: load on join, save on leave and BindToClose, UpdateAsync vs SetAsync, session locking and OrderedDataStore leaderboards. Use for lost player data, items duplicating after teleport, or "too many requests" errors. Not for engine-neutral saves (`save-systems`), Luau basics (`roblox-luau`) or economy numbers (`roblox-simulator-economy`). |
| `roblox-ui` | Roblox UI with ScreenGui and PlayerGui: ResetOnSpawn, UDim2 scale and offset, UIListLayout flex, safe areas, StyleSheet, gamepad selection and touch controls. Use for Roblox HUDs, shops or settings menus, or UI that clips on phones, resets on respawn or loses controller focus. Load `game-ui-ux` too. Not for input mapping (`input-systems`) or purchase checks (`roblox-networking`). |
| `roblox-characters` | Roblox player characters: CharacterAdded lifecycle, Humanoid and HumanoidRootPart, R6, R15 and custom rigs, respawn and Tools. Use when a character script breaks after respawn, animations do not play or replicate, or sprint code fights the Humanoid. Not for hit validation (`roblox-networking`), forces and raycasts (`roblox-physics`) or cameras (`camera-systems`). |
| `roblox-physics` | Roblox physics and spatial queries: assemblies, constraints, collision groups, Raycast and Shapecast, and network ownership. Use when parts fall through or jitter, Touched is unreliable, a ray hits the shooter, or BodyMovers need replacing. Not for hit legitimacy (`roblox-networking`), Humanoid movement (`roblox-characters`) or engine-neutral tuning (`physics-tuning`). |
| `roblox-studio-workflow` | Safely edits an existing Roblox place or Rojo project: finds the source of truth and proves changes with the right test mode or Studio MCP (execute_luau). Use when an agent edits a .rbxl or Rojo project, works through Studio MCP tools, or must report what was tested. Not for installing Studio MCP (`roblox-get-started`) or the feature code (`roblox-luau`, `roblox-ui`). |
| `roblox-simulator-economy` | Roblox simulator, tycoon and idle-game economies in Luau: upgrade cost curves, income per second, rebirth pacing, big-number formatting and paid-egg odds, with a Lune calculator. Use for baseCost or rebirth numbers or unearned currency. Not for DataStores (`roblox-datastores`), remote limits (`roblox-networking`), shop layout (`roblox-ui`) or wave economies (`tower-defense`). |

### Design disciplines

| Skill | What it does and when it triggers |
|---|---|
| `game-feel` | Adds juice to a working Roblox mechanic: camera shake, hit-stop via animation speed, TweenService pops, Highlight flashes, ParticleEmitter bursts and knockback. Use when a hit, jump, pickup or button press works but feels flat or weightless. Not for camera follow (`camera-systems`), input buffering (`input-systems`), HUD layout (`game-ui-ux`) or sound mixing (`audio-design`). |
| `camera-systems` | Roblox camera control: Workspace.CurrentCamera, CameraType Custom vs Scriptable, CameraSubject, BindToRenderStep priorities, zoom limits, FieldOfView, cutscenes with TweenService, occlusion and restoring control after a cutscene. Use for custom cameras, over-the-shoulder, top-down, fixed angle or cutscenes. Not for shake or punch effects (`game-feel`) or input binding (`input-systems`). |
| `input-systems` | Roblox input: ContextActionService actions, UserInputService events, touch buttons, gamepad thumbsticks, rebinding, input buffering and coyote time, and sending intents to the server. Use when binding keys, supporting mobile and console, or fixing input that is ignored or fires while typing in chat. Not for camera (`camera-systems`) or remote validation (`roblox-networking`). |
| `physics-tuning` | Tunes Roblox physics feel: Workspace.Gravity, Humanoid jump and walk numbers, CustomPhysicalProperties, constraints (LinearVelocity, VectorForce, AlignPosition), collision groups, tunnelling and network ownership. Use when jumps are floaty, objects jitter, fast projectiles pass through walls or vehicles feel wrong. Not for raycast API details (`roblox-physics`) or character rigs (`roblox-characters`). |
| `performance-optimization` | Finds and fixes Roblox performance problems: MicroProfiler, Developer Console, StreamingEnabled, part and mesh cost, per-frame script cost, memory, remote traffic, object pooling and Parallel Luau. Use when a place has low FPS, long load times, memory warnings, server lag or mobile crashes. Not for physics feel (`physics-tuning`) or save throttling (`roblox-datastores`). |
| `game-ui-ux` | Game UI and UX design for Roblox: HUD hierarchy, mobile thumb zones, safe areas and the top bar, gamepad navigation, feedback, onboarding and accessibility. Use when designing or reviewing HUDs, menus, shops and tutorials. For the Instance and layout API (ScreenGui, UIListLayout, constraints) use `roblox-ui`; for button input use `input-systems`. |
| `audio-design` | Roblox audio: Sound instances, SoundGroups for mixing, 3D rolloff, SoundService reverb, preloading with ContentProvider, effect instances (reverb, EQ, compressor), music and ambience, and sound permissions. Use when adding or fixing SFX, music, ambience or mixing. Not for visual feedback (`game-feel`) or UI layout (`game-ui-ux`). |
| `level-design` | Level and map design in Roblox Studio: scale in studs, jump and gap metrics, greyboxing with Parts, spawns and checkpoints, Terrain, lighting, streaming-friendly structure and playtest loops. Use when building or reviewing a map, obby course, arena or hub. Not for procedural generation (`procedural-gen`) or script logic (`roblox-luau`). |
| `save-systems` | Designs what and when a Roblox game saves: data schema, versioning and migration, autosave cadence, save on leave and BindToClose, session ownership and failure handling. Use when planning player data or fixing lost progress. For the DataStore API calls and limits use `roblox-datastores`. |
| `game-ai` | NPC AI in Roblox: PathfindingService paths, Humanoid:MoveTo, perception with raycasts and view cones, simple state machines, network ownership of NPCs and tick budgeting. Use when building enemies, pets, shopkeepers or followers that walk, chase or patrol. For structured decision logic use `ai-behavior-trees-utility-ai`. |
| `ai-behavior-trees-utility-ai` | Implements behavior trees and utility AI in Luau ModuleScripts for Roblox NPCs: Sequence, Selector, decorators, blackboards, scored actions with response curves, tick budgeting and debugging. Use when state machines get tangled or enemies need richer decisions. For movement and perception primitives use `game-ai`. |
| `procedural-gen` | Procedural generation in Roblox: seeded Random, math.noise terrain and Terrain voxels, room-graph dungeons from prefab Models, chunked generation without freezing the server, and sharing seeds between server and client. Use for random maps, dungeons, loot rolls and endless worlds. Not for hand-built maps (`level-design`). |
| `dialogue-systems` | NPC dialogue and quest conversations in Roblox: ProximityPrompt triggers, dialogue data as ModuleScript graphs, typewriter text with MaxVisibleGraphemes, choices, conditions, server-held state and localization. Use when building NPC talk, branching conversations or cutscene captions. Not for chat filtering of player text beyond the basics (see Gotchas). |
| `create-game-assets` | Gets art, models, audio and animations into a Roblox experience: Creator Store assets, importers, Asset Manager, Open Cloud uploads, SurfaceAppearance PBR, ImageLabel spritesheets, budgets and safety checks for free models. Use when sourcing, importing, optimizing or auditing assets. Not for audio mixing (`audio-design`) or performance profiling (`performance-optimization`). |

### Genres

| Skill | What it does and when it triggers |
|---|---|
| `platformer` | Platformers and obbies in Roblox: jump metrics, coyote time and jump buffering, checkpoints and stage tracking, kill bricks, moving and falling platforms, timers and anti-skip checks. Use when building obstacle courses, parkour or 3D platformers. Not for general input binding (`input-systems`) or level layout theory (`level-design`). |
| `fps-shooter` | First- and third-person shooters in Roblox: server-validated hitscan with Workspace:Raycast, client-side tracers and recoil, ammo and fire-rate rules, headshots, projectiles and basic lag tolerance. Use when building guns, tools and PvP or PvE combat. For remote validation details use `roblox-networking`; for raycast API use `roblox-physics`. |
| `rpg` | RPG systems in Roblox: stats, leveling curves, server-authoritative inventory and equipment, damage formulas, loot tables, quests and cooldowns with saved progression. Use when building character progression, items, quests or abilities. For saving use `save-systems`/`roblox-datastores`; for conversations `dialogue-systems`. |
| `roguelike` | Roguelikes and run-based games in Roblox: seeded runs, room generation, per-run vs permanent progression, reserved servers or per-party instances, weighted item rolls and permadeath rules. Use when building dungeon crawlers, roguelites or survivors-style games. For generation techniques use `procedural-gen`. |
| `tower-defense` | Tower defense in Roblox: waypoint paths, a single enemy mover loop, tower targeting with GetPartBoundsInRadius, server-validated placement, wave tables and economy. Use when building lane defense, wave survival or auto-battler-style games. For pathfinding on open maps use `game-ai`; for currency design `roblox-simulator-economy`. |
| `survival-crafting` | Survival and crafting games in Roblox: hunger and thirst ticks, harvestable resource nodes, recipes, building placement, day-night cycle and persistent bases within DataStore size limits. Use when building survival, sandbox or base-building experiences. For item and inventory structure use `rpg`; for saving `save-systems`. |
| `card-game` | Card and board-style games in Roblox: deck and hand data, seeded shuffles, hidden information kept on the server, turn state machines, validated actions, card UI with drag and tweens, and matchmaking via reserved servers. Use when building CCGs, poker-style or turn-based tabletop games. |
| `puzzle` | Puzzle games in Roblox: grid state in tables separate from visuals, deterministic move rules, undo stacks, level data in ModuleScripts, win checks, hints, solvability tests and 3D or UI rendering. Use for sokoban, match-3, sliding, logic or physics-light puzzle rooms. |
| `visual-novel` | Visual novels and story games in Roblox: ScreenGui scene playback, background and sprite ImageLabels with tween transitions, typewriter text, branching choices, script data in ModuleScripts, flags saved per player and localization. Use for narrative, dating-sim or interactive-fiction experiences. For NPC talk in a 3D world use `dialogue-systems`. |

### Workflow

| Skill | What it does and when it triggers |
|---|---|
| `game-docs` | Writes lean design documents for a Roblox experience: pitch, core loop, session length, platforms, monetization, data schema, remote contract table and a feature checklist. Use when starting a project, scoping a feature or handing work to teammates or agents. Not for code (`roblox-luau`). |
| `game-jam` | Ships a Roblox game in a short jam (24-72 hours): scope cutting, Team Create, early publishing, a daily plan, a polish budget and a release checklist. Use when time-boxed or racing a deadline. For a throwaway test of one idea use `prototype-fast`. |
| `prototype-fast` | Quickly tests one Roblox game idea with greybox Parts and a few scripts: a one-hour loop, a tuning table in Attributes, kill criteria and what to skip. Use to answer "is this fun?" before building properly. Not for production architecture (`roblox-luau`) or a timed jam (`game-jam`). |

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
