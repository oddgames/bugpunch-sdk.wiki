# Search.Text

Find UI elements by their displayed text content.

> **Note**: In v1.0.29+, the `By` prefix was removed. Use `Text()` instead of `ByText()`.

> **Breaking Change (v1.0.38)**: `Text()` now matches only the element with the text component directly attached. To find parent containers (like buttons) containing text, use `HasChild(Text(...))` or `HasDescendant(Text(...))`. See [[Search.Hierarchy]] for details.

## Syntax

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

Search.Text(string pattern, bool ignoreCase = true)

// Or using the static helper from ActionExecutor:
Text(string pattern, bool ignoreCase = true)

// Or implicit string conversion:
"pattern"
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Text pattern to match (supports `*` wildcards and `|` OR) |
| `ignoreCase` | bool | If `true` (default), matching is case-insensitive |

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

## Finding Parent Containers by Text

`Text()` matches only elements with text components directly attached. To find parent containers (like buttons) that contain text:

```csharp
// Find a button that contains "Submit" text
await Click(HasChild(Text("Submit")).Type<Button>());

// Or using HasDescendant for deeper nesting:
await Click(HasDescendant(Text("Play")).Type<Button>());

// Button
//   └── TextContainer
//         └── Text ("Play")  ← Text() matches this
// HasDescendant(Text("Play")).Type<Button>() matches the Button
```

### Migration from v1.0.37 and earlier

```csharp
// OLD (v1.0.37): Text() would match parent button containing text
await Click(Text("Submit"));

// NEW (v1.0.38+): Use HasChild or HasDescendant
await Click(HasChild(Text("Submit")));
// Or with explicit type:
await Click(HasChild(Text("Submit")).Type<Button>());
```

## Case Sensitivity

By default, text matching is case-insensitive:

```csharp
await Click("Submit");   // Matches "Submit", "SUBMIT", "submit"
```

To require exact case matching, pass `ignoreCase: false`:

```csharp
await Click(Text("Submit", ignoreCase: false));  // Only matches "Submit"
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

## Migration History

### From v1.0.23 (prefix change)

```csharp
// Old API
await Click(Text("Submit"));

// New API (v1.0.29+)
await Click("Submit");
```

### From v1.0.37 (behavior change)

In v1.0.38, `Text()` no longer matches parent elements containing text. Use `HasChild()` or `HasDescendant()`:

```csharp
// v1.0.37 and earlier: Text() matched parent buttons
await Click(Text("Submit").Type<Button>());

// v1.0.38+: Use HasChild to find parents by text content
await Click(HasChild(Text("Submit")).Type<Button>());

// Or HasDescendant for deeper nesting
await Click(HasDescendant(Text("Submit")).Type<Button>());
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
