# Search.Any

Find elements by matching one pattern against name, text, texture, or path at once.

## Syntax

```csharp
// Shortcut (using static ODDGames.BugpunchSdk.ActionExecutor)
Any(string pattern)

// Chainable method on any Search
new Search().Any(string pattern)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pattern` | string | Pattern to match (supports `*` wildcards and `|` OR, case-insensitive) |

## What It Matches

An element is included if the pattern matches **any** of:

| Property | Same rules as |
|----------|---------------|
| GameObject name | `Name()` |
| Text on the object (`TMP_Text` / legacy `Text`) | `Text()` |
| Sprite / texture name on the object or its children | `Texture()` |
| Full hierarchy path, e.g. `/Canvas/Panel/Button` | `Path()` |

Each is a whole-string match, so use wildcards for "contains".

## Examples

### Basic Usage

```csharp
// Name "SettingsButton", text "Settings", sprite "settings_icon", or path ".../Settings"
await Click(Any("*Settings*").First());
```

### Wildcards and OR

```csharp
await Click(Any("btn_*"));
await WaitFor(Any("*Panel"));
await Click(Any("*settings*|*options*|*preferences*"));
await Click(Any("*close*|*cancel*|*back*|X"));
```

Because the path pattern `*Settings*` also matches every descendant of an object named `Settings`, broad `Any` patterns often match several objects. Add `.First()`, a `Type<T>()` filter, or a region to pick one.

## When to Use Any

| Scenario | Recommendation |
|----------|----------------|
| Not sure how the element is identified | `Any()` |
| Element has consistent naming | `Name()` |
| Element has visible text | `Text()` |
| Element has a distinctive icon | `Texture()` |
| Need precise matching | The specific method |

`Any` is useful for exploratory scripts and for UIs that identify the same control differently across scenes.

## Chaining

```csharp
// "settings" that's a button
await Click(Any("*settings*").Type<Button>());

// "close" in the top-right
await Click(Any("*close*|X").InRegion(ScreenRegion.TopRight));

// "submit" that's interactable
await Click(Any("*submit*").Interactable().First());
```

## Performance

`Any` evaluates four properties per candidate (including a texture scan of the object's children), so it costs more than a single specific condition. Prefer `Text()` or `Name()` when you know which one applies.

## Debugging/Exploration

```csharp
var userElements = await FindAll<RectTransform>(Any("*user*"));
foreach (var el in userElements)
{
    Debug.Log($"Found: {el.name}");
}
```

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Text]]
- [[Search.Texture]]
- [[Search.Path]]
- [[Search Chaining]]
