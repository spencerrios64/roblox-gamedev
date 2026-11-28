---
name: game-jam
description: >
  Ships a Roblox game in a short jam (24-72 hours): scope cutting, Team Create, early publishing,
  a daily plan, a polish budget and a release checklist. Use when time-boxed or racing a deadline.
  For a throwaway test of one idea use `prototype-fast`.
---

# Roblox game jam plan

Finish something small and playable on phone and PC. Publish early and often.

## Workflow

1. **Hour 0-1: scope.** One verb, one loop, one map. Write the pitch and a cut list (`game-docs`).
2. **Publish an empty place now.** `File > Publish to Roblox As...`, set it **Public** or shared with your team, and enable the Game Settings you need (`Security > Enable Studio Access to API Services` only if you use DataStores).
3. **Collaborate** with **Team Create** (Home > Collaborate) so teammates edit the same place; split by area (map, scripts, UI) to avoid conflicts.
4. **Build vertically:** greybox, core mechanic, win/lose, then content.
5. **Test often:** `Test > Clients and Servers` with 2 players; the device emulator for phones.
6. **Last 20%: polish and ship:** icon, thumbnail, name, description, genre, Maturity questionnaire, mobile controls, spawn safety, no Output errors.
7. **Submit** the game link and a short how-to-play.

## Defaults that save hours

- Use the default character, camera and controls (`input-systems` only if needed).
- Use Roblox's built-in `leaderstats` for score, `ProximityPrompt` for interaction, `TweenService` for animation.
- Skip DataStores unless saving is the point (`save-systems`).
- Free models only if you audit their scripts (`create-game-assets`).
- Use one RemoteEvent module with validation (`roblox-networking`).

## Release checklist

- Play through start to finish with a fresh account.
- No red Output errors on client or server.
- Works on a phone-sized screen; touch can do everything.
- Respawn does not break anything (`roblox-characters`).
- Exploit sanity check: client cannot grant itself score or currency.
- Game page: icon, thumbnails, description, tags.

## Gotchas

- **Scope creep** kills jams; every new idea replaces something.
- **Unpublished changes** are lost if Studio crashes; save and publish each milestone.
- **Team Create merge confusion**: do not both edit the same script; use separate scripts per person.
- **Last-minute DataStore** or monetization additions break builds; cut them.
- **Not testing on mobile** until the end reveals UI that cannot be tapped.
- **Studio-only behavior** (instant `WaitForChild`, no latency); test as a real client.

## Related skills

`prototype-fast`, `game-docs`, `level-design`, `roblox-studio-workflow`, `roblox-networking`.
