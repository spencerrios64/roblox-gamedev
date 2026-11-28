---
name: game-ui-ux
description: >
  Game UI and UX design for Roblox: HUD hierarchy, mobile thumb zones, safe areas and the top bar,
  gamepad navigation, feedback, onboarding and accessibility. Use when designing or reviewing HUDs,
  menus, shops and tutorials. For the Instance and layout API (ScreenGui, UIListLayout, constraints)
  use `roblox-ui`; for button input use `input-systems`.
---

# Game UI/UX for Roblox

Most Roblox players are on phones. Design for a thumb on a 6-inch screen first, then scale up.
Implementation details (ScreenGui setup, layouts, constraints, scaling) live in `roblox-ui`.

## Workflow

1. **List what the player needs at a glance** (health, currency, objective). Everything else is a menu.
2. **Set a hierarchy:** always-on HUD (small, edges), contextual prompts (near the action), menus (pause
   the player's attention, not the game).
3. **Lay out for thumbs.** Primary actions bottom-right, movement bottom-left (the default thumbstick),
   keep both zones clear. Put rarely used buttons top-right.
4. **Respect the top bar.** The Roblox top-left menu and chat icons occupy that area; keep your HUD
   out of it (`ScreenGui.ScreenInsets`, `ScreenInsets = DeviceSafeInsets` or `TopbarSafeInsets`).
5. **Make every screen gamepad-navigable** (selectable buttons, a selection image, logical order).
6. **Give every action feedback** within 100 ms: sound, tween, number pop (`game-feel`).
7. **Onboard by doing:** one prompt at a time, tied to a real action; never a wall of text.
8. **Test** with the Studio device emulator (phone portrait and landscape, tablet) and a gamepad.

## Patterns

- **Scale layouts, not pixels:** `UDim2.fromScale`, `UIAspectRatioConstraint`, `UISizeConstraint`, `UIScale`.
- **Text:** `TextScaled` with `UITextSizeConstraint` (min 14, max ~40); minimum readable body ~16 px on phone.
- **Touch targets:** at least 44 x 44 px; spacing at least 8 px.
- **Shops/inventories:** grid via `UIGridLayout` inside a `ScrollingFrame`, `AutomaticCanvasSize = Y`.
- **Currency and prices:** abbreviate large numbers (`1.2K`, `3.4M`) and keep the unit icon fixed.
- **Prompts:** use `ProximityPrompt` for world interaction (works across devices) instead of custom buttons.
- **Purchases:** always show price, what you get and a cancel; real-money prompts use `MarketplaceService` (`roblox-simulator-economy`).

## Gotchas

- **Fixed pixel sizes** break on phones; test at 360x640 and 1920x1080.
- **UI behind the Roblox top bar or under the home indicator** is unclickable; use safe-area insets.
- **No gamepad focus** leaves console players stuck; set `Selectable` and `GuiService.SelectedObject`.
- **Color-only meaning** fails colorblind players; add icons or shape.
- **Text over busy 3D** needs an outline (`UIStroke`) or a backing panel.
- **Too many simultaneous HUD elements** hide the game; hide non-essential ones in combat.
- **Modal menus that cannot be closed on mobile** (no Escape key); always provide an on-screen close button.
- **Server-authoritative values only** are shown; never trust a UI-computed price or balance.

## Related skills

`roblox-ui` (the implementation API), `input-systems`, `game-feel`, `roblox-simulator-economy`, `dialogue-systems`.
