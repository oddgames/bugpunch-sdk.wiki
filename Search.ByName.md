# Search.ByName

Find GameObjects by their name in the hierarchy.

## Syntax

```csharp
Search.ByName(string pattern)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | GameObject name pattern (supports `*` wildcards) |

## Examples

### Exact Name Match

```csharp
// Find GameObject named exactly "MainMenu"
await Click(Search.ByName("MainMenu"));

// Find and wait for a panel
await Wait(Search.ByName("LoadingScreen"), seconds: 10);
```

### Wildcard Patterns

```csharp
// Match any name starting with "Button"
await Click(Search.ByName("Button*"));

// Match any name ending with "Panel"
await Wait(Search.ByName("*Panel"));

// Match any name containing "Player"
var player = await Find<Transform>(Search.ByName("*Player*"));
```

### Finding Specific Components

```csharp
// Find a Button component on a named GameObject
var button = await Find<Button>(Search.ByName("SubmitButton"));

// Find a Slider by name
var slider = await Find<Slider>(Search.ByName("VolumeSlider"));
```

## When to Use ByName vs ByText

| Use Case | Method |
|----------|--------|
| Finding panels, containers, root objects | `Search.ByName()` |
| Finding buttons by their label | `Search.ByText()` or implicit string |
| Finding specific GameObjects in hierarchy | `Search.ByName()` |
| Finding any element displaying specific text | `Search.ByText()` |

```csharp
// Panel containers - use ByName
await Wait(Search.ByName("SettingsPanel"));

// Buttons with text labels - use ByText (or implicit string)
await Click("Submit");  // Implicit ByText
await Click(Search.ByText("Submit"));  // Explicit ByText
```

## Implicit String Conversion

When you pass a plain string to test actions, it's converted to `Search.ByText()`, not `Search.ByName()`:

```csharp
// These are equivalent:
await Click("Submit");
await Click(Search.ByText("Submit"));

// To search by name, you must be explicit:
await Click(Search.ByName("SubmitButton"));
```

## Chaining

Combine with other search conditions:

```csharp
// Find named object with specific component state
await Click(
    Search.ByName("SubmitButton")
        .With<Button>(b => b.interactable)
);

// Find named object including inactive
var hidden = await Find<Transform>(
    Search.ByName("HiddenPanel").IncludeInactive()
);
```

## Related Pages

- [[Search Queries]]
- [[Search.ByText]]
- [[Search Chaining]]
