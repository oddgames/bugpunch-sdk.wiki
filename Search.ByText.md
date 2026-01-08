# Search.ByText

Find UI elements by their displayed text content.

## Syntax

```csharp
Search.ByText(string pattern)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Text pattern to match (supports `*` wildcards) |

## Supported Text Components

- `UnityEngine.UI.Text` (Legacy UI)
- `TMPro.TMP_Text` (TextMeshPro)
- `TMPro.TextMeshProUGUI` (TextMeshPro UI)

## Examples

### Basic Text Matching

```csharp
// Click button with exact text "Submit"
await Click(Search.ByText("Submit"));

// Using implicit string conversion (equivalent)
await Click("Submit");

// Wait for text to appear
await Wait(Search.ByText("Loading Complete"), seconds: 10);
```

### Wildcard Patterns

```csharp
// Match text starting with "Level"
await Click(Search.ByText("Level*"));

// Match text ending with "..."
await Wait(Search.ByText("*..."));

// Match text containing "Error"
await Wait(Search.ByText("*Error*"), seconds: 5);
```

### Finding Text Components

```csharp
// Get the Text component to read its value
var label = await Find<Text>(Search.ByText("Score:*"));
Debug.Log($"Found: {label.text}");

// Get TMP_Text component
var tmpLabel = await Find<TMP_Text>(Search.ByText("Player*"));
```

## Implicit String Conversion

Plain strings passed to test actions are automatically converted to `Search.ByText()`:

```csharp
// These are all equivalent:
await Click("Play");
await Click(Search.ByText("Play"));

// Wildcards work with implicit conversion too:
await Click("Level *");
```

## Finding Clickable Elements

When you search by text, the framework finds the text element and then looks for clickable components (Button, Toggle, etc.) in the hierarchy:

```csharp
// Finds "Submit" text, then clicks its parent Button
await Click("Submit");

// Works even if text is nested:
// Button
//   └── Text ("Submit")
```

## Case Sensitivity

Text matching is case-sensitive by default:

```csharp
await Click("Submit");   // Matches "Submit"
await Click("SUBMIT");   // Matches "SUBMIT" (different)
await Click("submit");   // Matches "submit" (different)
```

## Chaining

Combine with other conditions:

```csharp
// Find text on an interactable button
await Click(
    Search.ByText("Submit")
        .With<Button>(b => b.interactable)
);

// Find text within a specific type of component
var toggle = await Find<Toggle>(Search.ByText("Enable Notifications"));
```

## Best Practices

1. **Use exact text when possible** - More reliable than wildcards
2. **Include punctuation** - "Username:" is more specific than "Username"
3. **Consider localization** - Text may change, consider using `ByName` for stable identifiers

## Related Pages

- [[Search Queries]]
- [[Search.ByName]]
- [[Search.ByAdjacent]]
- [[Search Chaining]]
