# Search.Name

Find GameObjects by their name in the hierarchy.

## Syntax

```csharp
// Shortcut (using static ODDGames.BugpunchSdk.ActionExecutor)
Name(string pattern)

// Chainable method on any Search
new Search().Name(string pattern, bool ignoreCase = true)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | GameObject name pattern (supports `*` wildcards and `|` OR) |
| `ignoreCase` | bool | If `true` (default), matching is case-insensitive. Only on the chainable method. |

## Examples

### Exact Name Match

```csharp
// Find GameObject named exactly "MainMenu" (ignoring case)
await Click(Name("MainMenu"));

// Wait up to 10 s for a panel
await WaitFor(Name("LoadingScreen"), 10f);
```

### Wildcard Patterns

```csharp
// Any name starting with "Button"
await Click(Name("Button*"));

// Any name ending with "Panel"
await WaitFor(Name("*Panel"));

// Any name containing "Player"
var player = await Find<Transform>(Name("*Player*"));
```

### OR Patterns

```csharp
// "OK" or "Confirm" or "Accept"
await Click(Name("OK|Confirm|Accept"));

// Combine with wildcards
await Click(Name("*Button|*Btn"));
```

### Getting Components

```csharp
var button = await Find<Button>(Name("SubmitButton"));
var slider = await Find<Slider>(Name("VolumeSlider"));
```

`Find<T>` returns the `T` on the matched object, or failing that on its children, then its parents.

## When to Use Name vs Text

| Use Case | Method |
|----------|--------|
| Panels, containers, root objects | `Name()` |
| Buttons by their label | `Text()` |
| Stable identifiers that survive localization | `Name()` |
| Any element displaying specific text | `Text()` |

```csharp
// Panel containers - use Name
await WaitFor(Name("SettingsPanel"));

// Labels - use Text
await Click(Text("Submit"));
```

## Case Sensitivity

`Name()` is case-insensitive by default, so `Name("MainMenu")` also matches `mainmenu` and `MAINMENU`. To require exact case, use the chainable method with `ignoreCase: false`:

```csharp
// Only matches "MainMenu"
await Click(new Search().Name("MainMenu", ignoreCase: false));

// Case-sensitive with wildcards
await Click(new Search().Name("Button*", ignoreCase: false));
```

## Chaining

```csharp
// Named object with specific component state
await Click(Name("SubmitButton").With<Button>(b => b.interactable));

// Include inactive objects
var hidden = await Find<Transform>(Name("HiddenPanel").IncludeInactive());

// Restrict to a screen region
await Click(Name("Button*").InRegion(ScreenRegion.TopRight));
```

## Related Pages

- [[Search Queries]]
- [[Search.Text]]
- [[Search Chaining]]
