# Search.Adjacent

Find interactable UI elements (InputField, Dropdown, Slider, Toggle, Button) by their adjacent text labels using spatial proximity.

> **Note**: In v1.0.29+, this method was renamed from `ByAdjacent` to `Adjacent`, and the enum was renamed from `Adjacent` to `Direction`.

## Overview

In forms and settings panels, input fields are typically placed next to their labels. `Adjacent` finds the nearest interactable element in a specified direction from a text label.

```csharp
// Find input field to the right of "Username:" text
await TextInput(Adjacent("Username:"), "testuser");

// Find dropdown below "Category" text
await ClickDropdown(Adjacent("Category", Direction.Below), 2);
```

## Syntax

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

Search.Adjacent(string textPattern, Direction direction = Direction.Right)

// Or using the static helper from ActionExecutor:
Adjacent(string textPattern, Direction direction = Direction.Right)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `textPattern` | string | Pattern to match text label (supports `*` wildcards) |
| `direction` | Direction | Direction to search: `Right`, `Left`, `Below`, `Above` |

### Directions

| Direction | Description |
|-----------|-------------|
| `Direction.Right` | Find interactable to the right of text (default) |
| `Direction.Left` | Find interactable to the left of text |
| `Direction.Below` | Find interactable below text |
| `Direction.Above` | Find interactable above text |

## Examples

### Form Input

```csharp
// Horizontal form layout (labels on left, inputs on right)
await TextInput(Adjacent("Username:"), "john_doe");
await TextInput(Adjacent("Email:"), "john@example.com");
await TextInput(Adjacent("Password:"), "secret123");
```

### Settings Panel

```csharp
// Slider to the right of "Volume" label
await ClickSlider(Adjacent("Volume:"), 0.75f);

// Toggle to the right of "Enable Notifications" label
await Click(Adjacent("Enable Notifications:"));
```

### Vertical Layout

```csharp
// Input field below "Description" label
await TextInput(Adjacent("Description", Direction.Below), "My description");
```

### Left-Aligned Controls

```csharp
// Slider to the left of "Volume Level" label
await ClickSlider(Adjacent("Volume Level", Direction.Left), 0.5f);
```

### Wildcard Patterns

```csharp
// Match any text starting with "User"
await TextInput(Adjacent("User*"), "testuser");

// Match text containing "name"
await TextInput(Adjacent("*name*"), "John");
```

## How It Works

1. Finds all `Text` and `TMP_Text` components matching the pattern
2. For each matching text, calculates the world position
3. Finds all interactable components (InputField, TMP_InputField, Dropdown, TMP_Dropdown, Slider, Toggle, Button)
4. Scores each interactable based on:
   - Distance from the text
   - Alignment with the specified direction
   - Penalty for being in the wrong direction
5. Returns the interactable with the best score

### Supported Interactable Types

- `InputField` (Legacy)
- `TMP_InputField` (TextMeshPro)
- `Dropdown` (Legacy)
- `TMP_Dropdown` (TextMeshPro)
- `Slider`
- `Toggle`
- `Button`
- Any `Selectable`

## Related: Search.Near

For cases where alignment isn't important and you want the absolutely nearest element, use `Near`:

```csharp
// Find nearest interactable to "Settings" (any direction)
await Click(Near("Settings"));

// Find nearest interactable below "Options"
await Click(Near("Options", Direction.Below));
```

`Near` uses pure Euclidean distance without alignment penalties.

## Chaining

`Adjacent` can be combined with other search conditions:

```csharp
// Find adjacent input that's currently empty
await TextInput(
    Adjacent("Username:")
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "newuser"
);
```

## Migration from v1.0.23

```csharp
// Old API (v1.0.23)
await TextInput(Search.ByAdjacent("Username:", Adjacent.Right), "test");

// New API (v1.0.29+)
await TextInput(Adjacent("Username:", Direction.Right), "test");
// Or with default direction:
await TextInput(Adjacent("Username:"), "test");
```

## Best Practices

1. **Use unique label text** - Ensure labels are unique enough to avoid ambiguity
2. **Include punctuation** - Use "Username:" instead of "Username" for more precise matching
3. **Consider layout direction** - Use the appropriate direction for your UI layout
4. **Test with distractors** - Verify the correct element is found when multiple elements are nearby

## Related Pages

- [[Search.Near]]
- [[Search Queries]]
- [[Text Input]]
- [[Search Chaining]]
