# Search.Near

Find the nearest interactable UI element to a text label using pure Euclidean distance.

> **Added in v1.0.29**

## Overview

`Near` is similar to `Adjacent` but uses simple distance calculation without alignment penalties. Use this when you want the closest element regardless of precise alignment.

```csharp
// Find nearest interactable to "Settings" text (any direction)
await Click(Near("Settings"));

// Find nearest interactable below "Options" text
await Click(Near("Options", Direction.Below));
```

## Syntax

```csharp
Search.Near(string textPattern, Direction? direction = null)

// Or using the static helper from ActionExecutor:
using static ODDGames.UIAutomation.ActionExecutor;

Near(string textPattern, Direction? direction = null)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `textPattern` | string | Pattern to match text label (supports `*` wildcards) |
| `direction` | Direction? | Optional direction filter: `Right`, `Left`, `Below`, `Above` |

## Examples

### Any Direction (Default)

```csharp
// Find nearest interactable to "Settings" - searches all directions
await Click(Near("Settings"));

// Find nearest to "Center Flag" (useful for diagonal/offset layouts)
var item = await Find<Button>(Near("Center Flag"));
```

### With Direction Filter

```csharp
// Find nearest interactable below "Audio Settings"
await ClickSlider(Near("Audio Settings", Direction.Below), 0.5f);

// Find nearest to the right of "Player:"
await TextInput(Near("Player:", Direction.Right), "TestPlayer");
```

### Wildcard Patterns

```csharp
// Find nearest to any text containing "Volume"
await ClickSlider(Near("*Volume*"), 0.8f);
```

## Near vs Adjacent

| Feature | `Near` | `Adjacent` |
|---------|--------|------------|
| Distance calculation | Pure Euclidean | Weighted with alignment |
| Alignment preference | None | Same row/column preferred |
| Best for | Diagonal layouts, loose spacing | Form inputs, tight alignment |
| Direction parameter | Optional | Optional (default: Right) |

### When to Use Near

- Elements aren't strictly aligned with labels
- Diagonal or offset layouts
- You want the absolutely closest element
- Direction doesn't matter

### When to Use Adjacent

- Traditional form layouts (label: input)
- Elements are aligned horizontally or vertically
- You want elements on the same row/column prioritized

## How It Works

1. Finds all `Text` and `TMP_Text` components matching the pattern
2. For each matching text, calculates the center position
3. Finds all interactable components
4. If direction is specified, filters to only elements in that direction
5. Returns the element with the smallest Euclidean distance

## Chaining

```csharp
// Find nearest slider and ensure it's interactable
await ClickSlider(
    Near("Volume").Type<Slider>().Interactable(),
    0.75f
);
```

## Related Pages

- [[Search.Adjacent]]
- [[Search Queries]]
- [[Search Chaining]]
