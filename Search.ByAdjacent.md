# Search.ByAdjacent

Find interactable UI elements (InputField, Dropdown, Slider, Toggle) by their adjacent text labels using spatial proximity.

## Overview

In forms and settings panels, input fields are typically placed next to their labels. `ByAdjacent` finds the nearest interactable element in a specified direction from a text label.

```csharp
// Find input field to the right of "Username:" text
await TextInput(Search.ByAdjacent("Username:"), "testuser");

// Find dropdown below "Category" text
await ClickDropdown(Search.ByAdjacent("Category", Adjacent.Below), 2);
```

## Syntax

```csharp
Search.ByAdjacent(string textPattern, Adjacent direction = Adjacent.Right)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `textPattern` | string | Pattern to match text label (supports `*` wildcards) |
| `direction` | Adjacent | Direction to search: `Right`, `Left`, `Below`, `Above` |

### Directions

| Direction | Description |
|-----------|-------------|
| `Adjacent.Right` | Find interactable to the right of text (default) |
| `Adjacent.Left` | Find interactable to the left of text |
| `Adjacent.Below` | Find interactable below text |
| `Adjacent.Above` | Find interactable above text |

## Examples

### Form Input

```csharp
// Horizontal form layout (labels on left, inputs on right)
await TextInput(Search.ByAdjacent("Username:"), "john_doe");
await TextInput(Search.ByAdjacent("Email:"), "john@example.com");
await TextInput(Search.ByAdjacent("Password:"), "secret123");
```

### Settings Panel

```csharp
// Slider to the right of "Volume" label
await ClickSlider(Search.ByAdjacent("Volume:"), 0.75f);

// Toggle to the right of "Enable Notifications" label
await Click(Search.ByAdjacent("Enable Notifications:"));
```

### Vertical Layout

```csharp
// Input field below "Description" label
await TextInput(Search.ByAdjacent("Description", Adjacent.Below), "My description");
```

### Left-Aligned Controls

```csharp
// Slider to the left of "Volume Level" label
await ClickSlider(Search.ByAdjacent("Volume Level", Adjacent.Left), 0.5f);
```

### Wildcard Patterns

```csharp
// Match any text starting with "User"
await TextInput(Search.ByAdjacent("User*"), "testuser");

// Match text containing "name"
await TextInput(Search.ByAdjacent("*name*"), "John");
```

## How It Works

1. Finds all `Text` and `TMP_Text` components matching the pattern
2. For each matching text, calculates the world position
3. Finds all interactable components (InputField, TMP_InputField, Dropdown, TMP_Dropdown, Slider, Toggle)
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

## Chaining

`ByAdjacent` can be combined with other search conditions:

```csharp
// Find adjacent input that's currently empty
await TextInput(
    Search.ByAdjacent("Username:")
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "newuser"
);
```

## Best Practices

1. **Use unique label text** - Ensure labels are unique enough to avoid ambiguity
2. **Include punctuation** - Use "Username:" instead of "Username" for more precise matching
3. **Consider layout direction** - Use the appropriate direction for your UI layout
4. **Test with distractors** - Verify the correct element is found when multiple elements are nearby

## Related Pages

- [[Search Queries]]
- [[Text Input]]
- [[Search Chaining]]
