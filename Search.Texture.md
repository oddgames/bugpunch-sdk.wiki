# Search.Texture

Find elements by texture or sprite name across visual components: UI Images, RawImages, SpriteRenderers, and Renderer materials.

## Syntax

```csharp
// Shortcut (using static ODDGames.BugpunchSdk.ActionExecutor): Texture(string pattern)
var icon = Texture("icon_settings");

// Chainable method on any Search: .Texture(string pattern)
var iconButton = new Search().Type<Button>().Texture("icon_*");
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Texture/sprite name pattern (supports `*` wildcards and `|` OR, case-insensitive) |

## What It Checks

`Texture()` looks at the object **and its active children**, so a Button matches the sprite of its own Image or of an icon Image nested inside it.

| Component | Property checked |
|-----------|-----------------|
| `Image` | `sprite.name` |
| `RawImage` | `texture.name` |
| `SpriteRenderer` | `sprite.name` |
| Any `Renderer` (`MeshRenderer`, `SkinnedMeshRenderer`, `ParticleSystemRenderer`, `LineRenderer`, `TrailRenderer`, …) | every texture property of every shared material |

For `Image`, `RawImage` and `SpriteRenderer`, only the first such component found (on the object, else the first child) is checked. For renderers, every texture property the shader declares is checked, so this works with Built-in, URP, HDRP and custom shaders — including normal maps and other non-main textures.

## Examples

### Icon Buttons

```csharp
await Click(Texture("play_icon"));
await Click(Texture("icon_*"));
await Click(Texture("*settings*|*gear*|*cog*"));

// Only the Button that contains the gear icon
await Click(Texture("gear_*").Type<Button>());
```

### 2D and 3D Objects

```csharp
// 3D/2D objects only have screen bounds through a Renderer or Collider;
// add IncludeOffScreen() if they may be outside the camera view.
await Click(Texture("player_idle"));
await Click(Texture("wood_*"));
await Click(Texture("brick_normal"));   // matches normal maps too
```

## When to Use Texture

| Scenario | Recommendation |
|----------|----------------|
| Icon-only buttons (no text) | `Texture()` |
| Buttons with text labels | `Text()` |
| Buttons with both icon and text | `Text()`, or `Type<Button>().Texture(...)` |
| Dynamic images (RawImage) | `Texture()` with the texture name |
| 3D objects with a specific material | `Texture()` with the texture name |

## Getting Components

```csharp
var image = await Find<Image>(Texture("avatar_*"));
Debug.Log($"Sprite: {image.sprite.name}");

var icons = await FindAll<Image>(Texture("icon_*"));

var meshRenderer = await Find<MeshRenderer>(Texture("brick_*").IncludeOffScreen());
```

## Chaining

```csharp
// Icon inside a specific panel
await Click(Texture("star_icon").HasAncestor("RatingPanel"));

// Visible icon in the header region
await Click(Texture("notification_*").Visible().InRegion(ScreenRegion.TopRight));

// Interactable button carrying a specific icon
await Click(Type<Button>().Texture("submit_icon").Interactable());

// 3D object with a MeshRenderer
await Click(Texture("collectible_*").Type<MeshRenderer>());
```

Because a parent matches its children's textures, `Texture("x")` alone can match both an icon and the button holding it. Narrow it with `Type<T>()` when that matters.

## Best Practices

1. **Use descriptive texture names** - `icon_settings`, `btn_play`, `wood_diffuse`
2. **Use wildcards for variations** - `star_*` matches `star_empty`, `star_filled`, `star_half`
3. **Narrow with Type** - `Type<Button>()` for UI, `Type<MeshRenderer>()` for 3D

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Any]]
- [[Search Chaining]]
