# Search.Name

Find GameObjects by their name in the hierarchy.

> **Note**: In v1.0.29+, the `By` prefix was removed. Use `Name()` instead of `ByName()`.

## Syntax

```csharp
Search.Name(string pattern, bool ignoreCase = true)

// Or using the static helper from ActionExecutor:
using static ODDGames.UIAutomation.ActionExecutor;

Name(string pattern, bool ignoreCase = true)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | GameObject name pattern (supports `*` wildcards and `|` OR) |
| `ignoreCase` | bool | If `true` (default), matching is case-insensitive |

## Examples

### Exact Name Match

```csharp
// Find GameObject named exactly "MainMenu"
await Click(Name("MainMenu"));

// Find and wait for a panel
await Wait(Name("LoadingScreen"), seconds: 10);
```

### Wildcard Patterns

```csharp
// Match any name starting with "Button"
await Click(Name("Button*"));

// Match any name ending with "Panel"
await Wait(Name("*Panel"));

// Match any name containing "Player"
var player = await Find<Transform>(Name("*Player*"));
```

### OR Patterns

```csharp
// Match "OK" or "Confirm" or "Accept"
await Click(Name("OK|Confirm|Accept"));

// Combine with wildcards
await Click(Name("*Button|*Btn"));
```

### Finding Specific Components

```csharp
// Find a Button component on a named GameObject
var button = await Find<Button>(Name("SubmitButton"));

// Find a Slider by name
var slider = await Find<Slider>(Name("VolumeSlider"));
```

## When to Use Name vs Text

| Use Case | Method |
|----------|--------|
| Finding panels, containers, root objects | `Name()` |
| Finding buttons by their label | `Text()` or implicit string |
| Finding specific GameObjects in hierarchy | `Name()` |
| Finding any element displaying specific text | `Text()` |

```csharp
// Panel containers - use Name
await Wait(Name("SettingsPanel"));

// Buttons with text labels - use Text (or implicit string)
await Click("Submit");  // Implicit Text
await Click(Text("Submit"));  // Explicit Text
```

## Implicit String Conversion

When you pass a plain string to test actions, it's converted to `Text()`, not `Name()`:

```csharp
// These are equivalent:
await Click("Submit");
await Click(Text("Submit"));

// To search by name, you must be explicit:
await Click(Name("SubmitButton"));
```

## Case Sensitivity

By default, `Name()` matching is case-insensitive:

```csharp
// Default: case-insensitive (all match "MainMenu", "mainmenu", "MAINMENU")
await Click(Name("MainMenu"));
```

To require exact case matching, pass `ignoreCase: false`:

```csharp
// Case-sensitive: only matches "MainMenu" exactly
await Click(Name("MainMenu", ignoreCase: false));

// Case-sensitive with wildcards
await Click(Name("Button*", ignoreCase: false));
```

## Chaining

Combine with other search conditions:

```csharp
// Find named object with specific component state
await Click(
    Name("SubmitButton")
        .With<Button>(b => b.interactable)
);

// Find named object including inactive
var hidden = await Find<Transform>(
    Name("HiddenPanel").IncludeInactive()
);

// Find named object in specific region
await Click(Name("Button*").InRegion(ScreenRegion.TopRight));
```

## Migration from v1.0.23

```csharp
// Old API (deprecated)
// Search.ByName("Button")

// New API (v1.0.29+)
await Click(Name("Button"));
```

## Related Pages

- [[Search Queries]]
- [[Search.Text]]
- [[Search Chaining]]
