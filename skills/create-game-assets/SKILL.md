---
name: create-game-assets
description: >
  Gets art, models, audio and animations into a Roblox experience: Creator Store assets, importers,
  Asset Manager, Open Cloud uploads, SurfaceAppearance PBR, ImageLabel spritesheets, budgets and
  safety checks for free models. Use when sourcing, importing, optimizing or auditing assets. Not for
  audio mixing (`audio-design`) or performance profiling (`performance-optimization`).
---

# Creating and importing assets for Roblox

All uploaded assets are **moderated** and have an owner (you or a group). An asset your experience
cannot access fails to load. Always keep source files (Blender, PSD) outside Roblox.

## Workflow

1. **Decide the source:** make it, import it, or take it from the **Creator Store** (Toolbox).
2. **Audit anything from the Creator Store before use.** Delete or review every `Script`/`LocalScript`/`ModuleScript` inside free models; look for `require(<number>)`, `getfenv`, `loadstring`, hidden `HttpService` calls and obfuscated code.
3. **Import** through Studio: Asset Manager > Bulk Import, the 3D Importer (FBX/glTF/OBJ), image and audio importers.
4. **Budget** (confirm current limits on the Creator Hub): keep meshes low-poly, textures no larger than needed, and reuse assets (instancing is cheap, unique meshes are not).
5. **Set materials:** for PBR use `SurfaceAppearance` (ColorMap, NormalMap, MetalnessMap, RoughnessMap); for simple surfaces, `Material` + `Color`; global material overrides via `MaterialService` and `MaterialVariant`.
6. **Name and organize:** consistent names, one Model per asset, `PrimaryPart` and pivot at the base or center.
7. **Reference by ID** (`rbxassetid://123`) in code; keep IDs in one ModuleScript.
8. **Verify in Play:** assets load, scale matches (`level-design`), no missing textures in Output.

## Patterns

### Asset ID registry

```lua
-- ReplicatedStorage/Assets (ModuleScript)
return table.freeze({
    Sounds = table.freeze({ Hit = "rbxassetid://0", Coin = "rbxassetid://0" }),
    Images = table.freeze({ Sword = "rbxassetid://0" }),
})
```

### Spritesheet cell in an ImageLabel

```lua
local function setCell(label: ImageLabel, col: number, row: number, cell: Vector2)
    label.ImageRectSize = cell
    label.ImageRectOffset = Vector2.new(col * cell.X, row * cell.Y)
end
```

### Preload before gameplay

```lua
game:GetService("ContentProvider"):PreloadAsync({ workspace.Boss, "rbxassetid://0" })
```

### Programmatic upload (Open Cloud)

For pipelines, use the Open Cloud **Assets API** with an API key scoped to `asset:write` for a specific
user or group, upload the file, poll the returned operation, and store the resulting asset ID. Keep
the key outside the repo.

## Gotchas

- **Free-model backdoors**: an unreviewed script can give an attacker server code execution. Audit every script.
- **Private audio/images fail** for other players; ensure the asset is owned by the experience's owner/group or otherwise permitted.
- **Triangle and texture limits** reject or downgrade uploads; check the importer messages.
- **Wrong pivot or scale** makes `PivotTo` placement unpredictable; fix in the DCC tool or with a `PrimaryPart`.
- **Tiny repeated Parts** (thousands) cost more than one MeshPart.
- **Tileable textures** need `Texture` (tiles) instead of `Decal` (stretches).
- **Transparent PNG fringes** show on `Decal`; export with proper alpha.
- **Moderation delay**: new uploads can be pending; plan time before release.
- **Animations** must be published under the same owner as the place (or group) to play on rigs.

## Related skills

`performance-optimization`, `roblox-characters` (animations and rigs), `audio-design`, `level-design`, `roblox-ui` (images), `roblox-studio-workflow`.
