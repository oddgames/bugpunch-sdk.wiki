# Search.Adjacent

Find the interactable UI control (InputField, Dropdown, Slider, Toggle, Button, …) that sits next to a text label.

## Overview

In forms and settings panels, controls usually sit beside their labels. `Adjacent` finds the best-placed interactable in a given direction from a text label.

```csharp
// Input field to the right of "Username:"
await TextInput(Adjacent("Username:"), "testuser");

// Dropdown below "Category" — pick option index 2
await ClickDropdown(Adjacent("Category", Direction.Below), 2);
```

## Syntax

```csharp
// Shortcut (using static ODDGames.BugpunchSdk.ActionExecutor)
Adjacent(string textPattern, Direction direction = Direction.Right)

// Chainable method on any Search
new Search().Adjacent(string textPattern, Direction direction = Direction.Right)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `textPattern` | string | Label text pattern (supports `*` wildcards and `|` OR, case-insensitive) |
| `direction` | Direction | Where the control is relative to the label: `Right` (default), `Left`, `Below`, `Above` |

## Examples

### Form Input

```csharp
await TextInput(Adjacent("Username:"), "john_doe");
await TextInput(Adjacent("Email:"), "john@example.com");
await TextInput(Adjacent("Password:"), "secret123");
```

### Settings Panel

```csharp
// Slider right of "Volume:"
await ClickSlider(Adjacent("Volume:"), 0.75f);

// Toggle right of "Enable Notifications:"
await Click(Adjacent("Enable Notifications:"));
```

### Other Directions

```csharp
await TextInput(Adjacent("Description", Direction.Below), "My description");
await ClickSlider(Adjacent("Volume Level", Direction.Left), 0.5f);
```

### Wildcard Patterns

```csharp
await TextInput(Adjacent("User*"), "testuser");
await TextInput(Adjacent("*name*"), "John");
```

## How It Works

1. Finds every active `TMP_Text` and legacy `Text` whose text matches the pattern and has a non-empty screen rect.
2. For each label, considers every **interactable `Selectable`** in the scene (Button, Toggle, Slider, Scrollbar, Dropdown, TMP_Dropdown, InputField, TMP_InputField, and custom Selectables), skipping the label's own ancestors and descendants.
3. Keeps candidates whose centre lies on the requested side of the label's centre.
4. Scores each as the distance between the facing edges (e.g. label's right edge to control's left edge) plus **3 ×** the misalignment on the other axis.
5. The lowest score wins. A GameObject matches `Adjacent` if it is the winner for any matching label.

Screen-space bounds are used, so Overlay, Camera and World Space canvases all work.

## Related: Search.Near

When alignment doesn't matter, use `Near`, which orders results by plain distance to the label:

```csharp
await Click(Near("Settings").Type<Button>());
await Click(Near("Options", Direction.Below).Interactable());
```

See [[Search.Near]].

## Chaining

```csharp
// Adjacent input that's currently empty
await TextInput(
    Adjacent("Username:").With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "newuser"
);
```

## Best Practices

1. **Use unique label text** - avoid ambiguity between rows
2. **Include punctuation** - "Username:" is more precise than "Username"
3. **Match the layout direction** - pass the direction your UI actually uses
4. **Test with distractors** - verify the right control wins when several are nearby

## Related Pages

- [[Search.Near]]
- [[Search Queries]]
- [[Text Input]]
- [[Search Chaining]]
