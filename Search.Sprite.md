# Search.Sprite

Find UI elements by the sprite displayed in their `Image` component.

## Syntax

```csharp
Search.Sprite(string pattern)

// Or using the protected helper in UITestBehaviour:
Sprite(string pattern)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Sprite name pattern (supports `*` wildcards and `|` OR) |

## Examples

### Basic Sprite Matching

```csharp
// Find image with exact sprite name
await Click(Sprite("play_icon"));

// Find image with sprite name starting with "icon_"
await Click(Sprite("icon_*"));

// Find any settings-related icon
await Click(Sprite("*settings*|*gear*|*cog*"));
```

### Finding Icon Buttons

```csharp
// Click a button by its icon sprite
await Click(Sprite("close_icon"));

// Find the settings button by its gear icon
await Click(Sprite("gear_*").HasAncestor(Type<Button>()));
```

### Finding by Multiple Sprite Names

```csharp
// Match any of these sprites
await Click(Sprite("play|start|go"));

// Match pause or stop icons
await Click(Sprite("*pause*|*stop*"));
```

## When to Use Sprite

| Scenario | Recommendation |
|----------|----------------|
| Icon-only buttons (no text) | Use `Sprite()` |
| Buttons with text labels | Use `Text()` |
| Buttons with both icon and text | Use `Text()` or chain with `HasChild(Sprite(...))` |

### Icon-Only UI

Many mobile UIs use icon-only buttons. `Sprite` is ideal for these:

```csharp
// Media player controls
await Click(Sprite("play_icon"));
await Click(Sprite("pause_icon"));
await Click(Sprite("next_track"));

// Common UI icons
await Click(Sprite("home_*"));
await Click(Sprite("search_*"));
await Click(Sprite("menu_*|hamburger_*"));
```

## Finding Image Components

```csharp
// Get the Image component directly
var image = await Find<Image>(Sprite("avatar_*"));
Debug.Log($"Sprite: {image.sprite.name}");

// Find all images with a specific sprite pattern
var icons = await FindAll<Image>(Sprite("icon_*"));
```

## Chaining

Combine with other search conditions:

```csharp
// Find sprite inside a specific panel
await Click(Sprite("star_icon").HasAncestor("RatingPanel"));

// Find visible icon in header region
await Click(
    Sprite("notification_*")
        .Visible()
        .InRegion(ScreenRegion.TopRight)
);

// Find interactable button with specific icon
await Click(
    Sprite("submit_icon")
        .GetParent<Button>()
        .Interactable()
);
```

## Best Practices

1. **Use descriptive sprite names** - Name sprites like `icon_settings`, `btn_play`, etc.
2. **Use wildcards for variations** - `star_*` matches `star_empty`, `star_filled`, `star_half`
3. **Combine with hierarchy** - Use `GetParent<Button>()` when the sprite is a child of a button

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Any]]
- [[Search Chaining]]
