---
name: game-docs
description: >
  Writes lean design documents for a Roblox experience: pitch, core loop, session length, platforms,
  monetization, data schema, remote contract table and a feature checklist. Use when starting a
  project, scoping a feature or handing work to teammates or agents. Not for code (`roblox-luau`).
---

# Game docs for a Roblox experience

One short document the whole team (and agents) can read before touching Studio. Keep it in the repo
(`GDD.md`) or a team doc; update it when a decision changes.

## Workflow

1. **Write the pitch** in two sentences: who plays, what they do, why it is fun.
2. **Define the core loop** as a 3-6 step cycle and its length (for example: collect, upgrade, unlock zone, repeat; 1-3 minutes per cycle).
3. **State platforms and controls:** phone, tablet, PC, console, VR; which are supported at launch.
4. **List systems** and mark each: in scope, later, cut.
5. **Fill the technical tables** below (data, remotes). They prevent the most common bugs.
6. **Plan monetization honestly:** Game Passes, Developer Products, Premium Payouts, subscriptions; what is never sold (fairness, kid-safety).
7. **Keep a feature checklist** with status and an owner, and a playtest log.

## Template

```markdown
# <Experience name>
**Pitch:** <two sentences>
**Audience / platforms:** <ages, devices>
**Core loop:** 1) ... 2) ... 3) ...   (cycle ~ N min; session ~ M min)

## Systems
| System | Scope | Owner | Skills |
|---|---|---|---|
| Movement | in | | roblox-characters, input-systems |
| Economy | in | | roblox-simulator-economy |

## Data (what is saved)
| Key | Type | Default | Version added |
|---|---|---|---|
| coins | number | 0 | 1 |

## Remotes
| Name | Direction | Payload | Server validation |
|---|---|---|---|
| BuyItem | C->S | itemId: string | exists, affordable, rate-limited |

## Monetization
| Product | Type | Price | Effect |
|---|---|---|---|

## Risks and cuts
- ...

## Playtest log
| Date | Build | Findings |
```

## Gotchas

- **A document longer than the build** rots; keep it to what decisions need.
- **Remotes without validation notes** become exploits; require the column.
- **Monetization added last** distorts the loop; decide early which items are cosmetic and which affect play.
- **No platform decision** causes late rework of UI and controls.
- **Never record secrets** (Open Cloud keys, API tokens) in docs.
- **Undefined session length** makes retention and pacing impossible to tune.

## Related skills

`game-jam`, `prototype-fast`, `roblox-networking`, `save-systems`, `roblox-simulator-economy`.
