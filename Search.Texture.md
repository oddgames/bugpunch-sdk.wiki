# Search.Texture

Find elements by texture or sprite name across all visual components: UI Images, RawImages, SpriteRenderers, and 3D Renderer materials.

## Syntax

```csharp
Search.Texture(string pattern)

// Or using the static helper from ActionExecutor:
using static ODDGames.UIAutomation.ActionExecutor;
Texture(string pattern)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Texture/sprite name pattern (supports `*` wildcards and `|` OR) |

## Examples

### Basic Texture Matching

```csharp
// Find image with exact texture/sprite name
await Click(Texture("play_icon"));

// Find elements with texture name starting with "icon_"
await Click(Texture("icon_*"));

// Find any settings-related texture
await Click(Texture("*settings*|*gear*|*cog*"));
```

### Finding Icon Buttons

```csharp
// Click a button by its icon texture
await Click(Texture("close_icon"));

// Find the settings button by its gear icon
await Click(Texture("gear_*").HasAncestor(Type<Button>()));
```

### Finding by Multiple Texture Names

```csharp
// Match any of these textures
await Click(Texture("play|start|go"));

// Match pause or stop icons
await Click(Texture("*pause*|*stop*"));
```

## Supported Components

`Texture()` searches the following components:

### UI Components

| Component | Property Checked | Use Case |
|-----------|-----------------|----------|
| `Image` | `sprite.name` | Standard Unity UI images |
| `RawImage` | `texture.name` | Dynamic textures, video thumbnails, render textures |

### 2D Components

| Component | Property Checked | Use Case |
|-----------|-----------------|----------|
| `SpriteRenderer` | `sprite.name` | 2D game sprites |

### 3D Renderers

All Renderer types are searched, including their material textures:

| Component | Properties Checked | Use Case |
|-----------|-------------------|----------|
| `MeshRenderer` | All material textures | 3D objects |
| `SkinnedMeshRenderer` | All material textures | Animated characters |
| `ParticleSystemRenderer` | Material textures | Particle effects |
| `LineRenderer` | Material textures | Lines, laser beams |
| `TrailRenderer` | Material textures | Motion trails |
| `BillboardRenderer` | Material textures | Billboards |

### Material Texture Properties

For 3D renderers, the following shader texture properties are checked:

| Property | Description |
|----------|-------------|
| `_MainTex`, `_BaseMap`, `_BaseColorMap` | Albedo/diffuse texture |
| `_BumpMap`, `_NormalMap`, `_DetailNormalMap` | Normal maps |
| `_EmissionMap`, `_EmissiveColorMap` | Emission textures |
| `_MetallicGlossMap`, `_MaskMap` | Metallic/smoothness maps |
| `_OcclusionMap` | Ambient occlusion |
| `_ParallaxMap`, `_HeightMap` | Height/parallax maps |
| `_DetailAlbedoMap`, `_DetailMask` | Detail textures |
| `_SpecGlossMap` | Specular map |

## Usage Examples

```csharp
// Works with Image components (UI)
await Click(Texture("icon_settings"));

// Works with RawImage components (matches texture name)
await Click(Texture("avatar_texture"));

// Works with SpriteRenderer (2D games)
await Click(Texture("player_idle"));

// Works with 3D objects (MeshRenderer)
await Click(Texture("wood_diffuse"));

// Find object by normal map texture
await Click(Texture("brick_normal"));
```

## When to Use Texture

| Scenario | Recommendation |
|----------|----------------|
| Icon-only buttons (no text) | Use `Texture()` |
| Buttons with text labels | Use `Text()` |
| Buttons with both icon and text | Use `Text()` or chain with `HasChild(Texture(...))` |
| Dynamic images (RawImage) | Use `Texture()` with texture name |
| 3D objects with specific material | Use `Texture()` with texture name |
| Particle effects | Use `Texture()` with particle texture name |

### Icon-Only UI

Many mobile UIs use icon-only buttons. `Texture()` is ideal for these:

```csharp
// Media player controls
await Click(Texture("play_icon"));
await Click(Texture("pause_icon"));
await Click(Texture("next_track"));

// Common UI icons
await Click(Texture("home_*"));
await Click(Texture("search_*"));
await Click(Texture("menu_*|hamburger_*"));
```

### 3D Game Objects

Find objects by their material textures:

```csharp
// Find object with wood texture
await Click(Texture("wood_*"));

// Find character with specific skin
await Click(Texture("character_skin_01"));

// Find any metal objects
await Click(Texture("*metal*|*steel*"));
```

## Finding Components

```csharp
// Get the Image component directly
var image = await Find<Image>(Texture("avatar_*"));
Debug.Log($"Sprite: {image.sprite.name}");

// Find all images with a specific texture pattern
var icons = await FindAll<Image>(Texture("icon_*"));

// Find 3D renderer
var renderer = await Find<MeshRenderer>(Texture("brick_*"));
```

## Chaining

Combine with other search conditions:

```csharp
// Find texture inside a specific panel
await Click(Texture("star_icon").HasAncestor("RatingPanel"));

// Find visible icon in header region
await Click(
    Texture("notification_*")
        .Visible()
        .InRegion(ScreenRegion.TopRight)
);

// Find interactable button with specific icon
await Click(
    Texture("submit_icon")
        .GetParent<Button>()
        .Interactable()
);

// Find 3D object with texture in specific layer
await Click(
    Texture("collectible_*")
        .Type<MeshRenderer>()
);
```

## Best Practices

1. **Use descriptive texture names** - Name textures like `icon_settings`, `btn_play`, `wood_diffuse`, etc.
2. **Use wildcards for variations** - `star_*` matches `star_empty`, `star_filled`, `star_half`
3. **Combine with hierarchy** - Use `GetParent<Button>()` when the texture is a child of a button
4. **Use Type filter for 3D** - Combine with `Type<MeshRenderer>()` to target specific renderer types

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Any]]
- [[Search Chaining]]
