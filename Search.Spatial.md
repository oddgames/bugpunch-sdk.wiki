# Search Spatial Filters

Filter elements based on their screen position and visibility.

## Overview

Spatial filters let you find elements based on where they appear on screen. This is useful for:
- Finding elements in specific UI regions (top bar, bottom nav, etc.)
- Ensuring elements are actually visible before interacting
- Disambiguating elements by their screen location

## Filters

### InRegion (Predefined)

Filter to elements within a predefined screen region using a 3x3 grid.

```csharp
// Find buttons in the top-right corner
await Click(Type<Button>().InRegion(ScreenRegion.TopRight));

// Find elements in the center of the screen
await Click(Name("*Item*").InRegion(ScreenRegion.Center));
```

#### Available Regions

```
┌─────────────┬─────────────┬─────────────┐
│  TopLeft    │  TopCenter  │  TopRight   │
├─────────────┼─────────────┼─────────────┤
│ MiddleLeft  │   Center    │ MiddleRight │
├─────────────┼─────────────┼─────────────┤
│ BottomLeft  │BottomCenter │ BottomRight │
└─────────────┴─────────────┴─────────────┘
```

| Region | Description |
|--------|-------------|
| `ScreenRegion.TopLeft` | Upper-left third |
| `ScreenRegion.TopCenter` | Upper-middle third |
| `ScreenRegion.TopRight` | Upper-right third |
| `ScreenRegion.MiddleLeft` | Middle-left third |
| `ScreenRegion.Center` | Center of screen |
| `ScreenRegion.MiddleRight` | Middle-right third |
| `ScreenRegion.BottomLeft` | Lower-left third |
| `ScreenRegion.BottomCenter` | Lower-middle third |
| `ScreenRegion.BottomRight` | Lower-right third |

### InRegion (Custom Bounds)

Filter to elements within custom normalized bounds (0-1 range).

```csharp
// Left half of screen (x: 0-50%, y: 0-100%)
await Click(Type<Button>().InRegion(0f, 0f, 0.5f, 1f));

// Top quarter of screen
await Click(Name("*").InRegion(0f, 0.75f, 1f, 1f));

// Custom rectangle
await Click(Type<Slider>().InRegion(0.2f, 0.3f, 0.8f, 0.7f));
```

Parameters: `InRegion(xMin, yMin, xMax, yMax)` where:
- `xMin`, `xMax`: Horizontal bounds (0 = left, 1 = right)
- `yMin`, `yMax`: Vertical bounds (0 = bottom, 1 = top)

### Visible

Filter to elements that are currently visible in the viewport.

```csharp
// Find only visible buttons
await Click(Type<Button>().Visible().First());

// Get all visible items in a scroll view
var visibleItems = await FindAll<RectTransform>(Name("Item*").Visible());
```

This filters out elements that are:
- Outside the camera's view
- Scrolled out of a ScrollRect's viewport
- Behind other UI elements (based on rect bounds, not raycasting)

## Examples

### Navigation Bars

```csharp
// Click back button (usually top-left)
await Click(Name("*Back*|*Close*").InRegion(ScreenRegion.TopLeft));

// Click next button (usually bottom-right)
await Click(Text("Next|Continue").InRegion(ScreenRegion.BottomRight));

// Click settings in top-right corner
await Click(Sprite("settings_*").InRegion(ScreenRegion.TopRight));
```

### Scroll Views

```csharp
// Click first visible item in a list
await Click(Name("ListItem*").Visible().First());

// Count visible items
var visible = await FindAll<RectTransform>(Name("Item*").Visible());
Debug.Log($"{visible.Count} items currently visible");

// Scroll until item is visible, then click
await ScrollTo("ItemList", Text("Target Item"));
await Click(Text("Target Item").Visible());
```

### Disambiguation

```csharp
// Multiple "Submit" buttons - click the one at the bottom
await Click(Text("Submit").InRegion(ScreenRegion.BottomCenter));

// Multiple close buttons - click the one in top-right
await Click(Name("CloseButton").InRegion(ScreenRegion.TopRight).First());
```

### Combining with Other Filters

```csharp
// Find visible, interactable button in center region
await Click(
    Type<Button>()
        .Visible()
        .Interactable()
        .InRegion(ScreenRegion.Center)
        .First()
);

// Find slider in left half of screen, inside settings panel
await ClickSlider(
    Type<Slider>()
        .HasAncestor("SettingsPanel")
        .InRegion(0f, 0f, 0.5f, 1f),
    0.75f
);
```

## Use Cases

### Testing Different Screen Areas

```csharp
// Verify buttons exist in expected regions
Assert.IsNotNull(await Find<Button>(Name("Menu").InRegion(ScreenRegion.TopLeft)));
Assert.IsNotNull(await Find<Button>(Text("Play").InRegion(ScreenRegion.Center)));
Assert.IsNotNull(await Find<Button>(Name("Settings").InRegion(ScreenRegion.TopRight)));
```

### Responsive UI Testing

```csharp
// Check that navigation stays in bottom area
var navButtons = await FindAll<Button>(
    Type<Button>().HasAncestor("BottomNav").InRegion(0f, 0f, 1f, 0.15f)
);
Assert.Greater(navButtons.Count, 0, "Navigation should be at bottom");
```

## Related Pages

- [[Search Queries]]
- [[Search.Hierarchy]]
- [[Search.Ordering]]
- [[Search Chaining]]
