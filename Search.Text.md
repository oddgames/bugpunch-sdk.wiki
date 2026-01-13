# Search.Text

Find UI elements by their displayed text content.

> **Note**: In v1.0.29+, the `By` prefix was removed. Use `Text()` instead of `ByText()`.

## Syntax

```csharp
Search.Text(string pattern)

// Or using the protected helper in UITestBehaviour:
Text(string pattern)

// Or implicit string conversion:
"pattern"
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Text pattern to match (supports `*` wildcards and `|` OR) |

## Supported Text Components

- `UnityEngine.UI.Text` (Legacy UI)
- `TMPro.TMP_Text` (TextMeshPro)
- `TMPro.TextMeshProUGUI` (TextMeshPro UI)

## Examples

### Basic Text Matching

```csharp
// Click button with exact text "Submit"
await Click(Text("Submit"));

// Using implicit string conversion (equivalent)
await Click("Submit");

// Wait for text to appear
await Wait(Text("Loading Complete"), seconds: 10);
```

### Wildcard Patterns

```csharp
// Match text starting with "Level"
await Click(Text("Level*"));

// Match text ending with "..."
await Wait(Text("*..."));

// Match text containing "Error"
await Wait(Text("*Error*"), seconds: 5);
```

### OR Patterns

```csharp
// Match "OK" or "Okay" or "Confirm"
await Click(Text("OK|Okay|Confirm"));

// Combine with wildcards
await Click(Text("*Yes*|*OK*|*Confirm*"));
```

### Finding Text Components

```csharp
// Get the Text component to read its value
var label = await Find<Text>(Text("Score:*"));
Debug.Log($"Found: {label.text}");

// Get TMP_Text component
var tmpLabel = await Find<TMP_Text>(Text("Player*"));
```

## Implicit String Conversion

Plain strings passed to test actions are automatically converted to `Text()`:

```csharp
// These are all equivalent:
await Click("Play");
await Click(Text("Play"));
await Click(new Search("Play"));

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

Text matching is case-insensitive:

```csharp
await Click("Submit");   // Matches "Submit", "SUBMIT", "submit"
```

## Chaining

Combine with other conditions:

```csharp
// Find text on an interactable button
await Click(
    Text("Submit")
        .With<Button>(b => b.interactable)
);

// Find text within a specific type of component
var toggle = await Find<Toggle>(Text("Enable Notifications"));

// Find text in specific screen region
await Click(Text("Next").InRegion(ScreenRegion.BottomRight));
```

## Migration from v1.0.23

```csharp
// Old API
await Click(Search.ByText("Submit"));

// New API (v1.0.29+)
await Click(Text("Submit"));
// Or simply:
await Click("Submit");
```

## Best Practices

1. **Use exact text when possible** - More reliable than wildcards
2. **Include punctuation** - "Username:" is more specific than "Username"
3. **Consider localization** - Text may change, consider using `Name` for stable identifiers

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Adjacent]]
- [[Search Chaining]]
