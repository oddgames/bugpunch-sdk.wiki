# Search.ByPath

Find GameObjects by their hierarchy path.

## Syntax

```csharp
Search.ByPath(string path)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `path` | string | Hierarchy path using `/` separator (supports `*` wildcards) |

## Examples

### Exact Path Match

```csharp
// Find element at exact path
await Click(Search.ByPath("Canvas/MainMenu/PlayButton"));

// Find nested element
var label = await Find<Text>(Search.ByPath("Canvas/HUD/ScorePanel/ScoreLabel"));
```

### Wildcard Patterns

```csharp
// Match any child of MainMenu
await Click(Search.ByPath("Canvas/MainMenu/*"));

// Match element anywhere under Canvas
await Click(Search.ByPath("Canvas/*/PlayButton"));

// Match any path ending with a specific element
await Click(Search.ByPath("*/SubmitButton"));
```

### Partial Paths

```csharp
// Find by partial path (element name contains path)
var element = await Find<Transform>(Search.ByPath("MainMenu/Settings"));
```

## When to Use ByPath

| Scenario | Recommendation |
|----------|----------------|
| Disambiguate same-named elements | Use `ByPath` |
| Find element by unique name | Use `ByName` |
| Find element by display text | Use `ByText` |
| Stable reference to nested element | Use `ByPath` |

### Disambiguating Same-Named Elements

When multiple elements share the same name:

```csharp
// Two panels both have "Title" text
// Use path to specify which one
await Click(Search.ByPath("SettingsPanel/Header/Title"));
await Click(Search.ByPath("ProfilePanel/Header/Title"));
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
    Search.ByPath("Canvas/MainMenu/Buttons/*")
        .With<Button>(b => b.interactable)
);

// Include inactive elements in path search
var hidden = await Find<Transform>(
    Search.ByPath("Canvas/HiddenPanels/*").IncludeInactive()
);
```

## Related Pages

- [[Search Queries]]
- [[Search.ByName]]
- [[Search Chaining]]
