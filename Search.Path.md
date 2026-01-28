# Search.Path

Find GameObjects by their hierarchy path.

> **Note**: In v1.0.29+, the `By` prefix was removed. Use `Path()` instead of `ByPath()`.

## Syntax

```csharp
Search.Path(string path)

// Or using the static helper from ActionExecutor:
using static ODDGames.UIAutomation.ActionExecutor;
Path(string path)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | string | Hierarchy path using `/` separator (supports `*` wildcards) |

## Examples

### Exact Path Match

```csharp
// Find element at exact path
await Click(Path("Canvas/MainMenu/PlayButton"));

// Find nested element
var label = await Find<Text>(Path("Canvas/HUD/ScorePanel/ScoreLabel"));
```

### Wildcard Patterns

```csharp
// Match any child of MainMenu
await Click(Path("Canvas/MainMenu/*"));

// Match element anywhere under Canvas
await Click(Path("Canvas/*/PlayButton"));

// Match any path ending with a specific element
await Click(Path("*/SubmitButton"));
```

### Partial Paths

```csharp
// Find by partial path (element name contains path)
var element = await Find<Transform>(Path("MainMenu/Settings"));
```

## When to Use Path

| Scenario | Recommendation |
|----------|----------------|
| Disambiguate same-named elements | Use `Path` |
| Find element by unique name | Use `Name` |
| Find element by display text | Use `Text` |
| Stable reference to nested element | Use `Path` |

### Disambiguating Same-Named Elements

When multiple elements share the same name:

```csharp
// Two panels both have "Title" text
// Use path to specify which one
await Click(Path("SettingsPanel/Header/Title"));
await Click(Path("ProfilePanel/Header/Title"));
```

## Path Format

- Use `/` as the separator between hierarchy levels
- Path is matched against the full GameObject hierarchy
- Wildcards `*` match any single level

```
Scene Hierarchy:
Canvas
├── MainMenu
│   ├── Title
│   └── Buttons
│       ├── PlayButton
│       └── SettingsButton
└── SettingsPanel
    └── Title

Paths:
"Canvas/MainMenu/Title" → MainMenu's Title
"Canvas/SettingsPanel/Title" → SettingsPanel's Title
"Canvas/MainMenu/Buttons/PlayButton" → PlayButton
"*/PlayButton" → PlayButton (via wildcard)
```

## Chaining

Combine with other conditions:

```csharp
// Find path with specific component
var button = await Find<Button>(
    Path("Canvas/MainMenu/Buttons/*")
        .With<Button>(b => b.interactable)
);

// Include inactive elements in path search
var hidden = await Find<Transform>(
    Path("Canvas/HiddenPanels/*").IncludeInactive()
);

// Find path in specific screen region
await Click(Path("*/Buttons/*").InRegion(ScreenRegion.Center).First());
```

## Migration from v1.0.23

```csharp
// Old API (deprecated)
Search.ByPath("Canvas/MainMenu/PlayButton")

// New API (v1.0.29+)
Path("Canvas/MainMenu/PlayButton")
```

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search Chaining]]
