# Search.Text

Find UI elements by their displayed text content.

`Text()` matches only the GameObject that carries the text component itself — not a parent button containing it. To find the container, use `HasChild(Text(...))` or `HasDescendant(Text(...))` (see [[Search.Hierarchy]]).

## Syntax

```csharp
// Shortcut (using static ODDGames.BugpunchSdk.ActionExecutor)
Text(string pattern)

// Chainable method on any Search
new Search().Text(string pattern, bool ignoreCase = true)

// Constructor shorthand for new Search().Text(pattern)
new Search(string textPattern)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Text pattern to match (supports `*` wildcards and `|` OR) |
| `ignoreCase` | bool | If `true` (default), matching is case-insensitive. Only on the chainable method. |

## Supported Text Components

- `TMPro.TMP_Text` (covers `TextMeshProUGUI` and `TextMeshPro`)
- `UnityEngine.UI.Text` (legacy UI)

## Examples

### Basic Text Matching

```csharp
// Click the element showing exactly "Submit" (ignoring case)
await Click(Text("Submit"));

// Wait up to 10 s for text to appear
await WaitFor(Text("Loading Complete"), 10f);
```

Clicking a label taps its screen position, which normally lands on the button underneath.

### Wildcard Patterns

```csharp
// Text starting with "Level"
await Click(Text("Level*"));

// Text ending with "..."
await WaitFor(Text("*..."));

// Text containing "Error"
await WaitFor(Text("*Error*"), 5f);
```

### OR Patterns

```csharp
await Click(Text("OK|Okay|Confirm"));
await Click(Text("*Yes*|*OK*|*Confirm*"));
```

### Reading Text Components

```csharp
var label = await Find<Text>(Text("Score:*"));
Debug.Log($"Found: {label.text}");

var tmpLabel = await Find<TMP_Text>(Text("Player*"));

// Or read the text directly
string score = await GetValue<string>(Text("Score:*"));
```

## Finding Parent Containers by Text

```csharp
// Button whose immediate child shows "Submit"
await Click(Type<Button>().HasChild(Text("Submit")));

// Button with the label nested deeper
await Click(Type<Button>().HasDescendant(Text("Play")));

// Button
//   └── TextContainer
//         └── Label ("Play")   ← Text("Play") matches this
// Type<Button>().HasDescendant(Text("Play")) matches the Button
```

`Find<T>` also walks to parents, so `Find<Toggle>(Text("Enable Notifications"))` returns the toggle that owns the label.

## Case Sensitivity

`Text("Submit")` matches "Submit", "SUBMIT" and "submit". For exact case, use the chainable method:

```csharp
await Click(new Search().Text("Submit", ignoreCase: false));  // Only "Submit"
```

## Chaining

```csharp
// Label inside a specific panel
await Click(Text("Submit").HasAncestor("LoginPanel"));

// Label in a screen region
await Click(Text("Next").InRegion(ScreenRegion.BottomRight));
```

## Best Practices

1. **Use exact text when possible** - more reliable than wildcards
2. **Include punctuation** - "Username:" is more specific than "Username"
3. **Consider localization** - text changes per language; use `Name` for stable identifiers

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Adjacent]]
- [[Search Chaining]]
