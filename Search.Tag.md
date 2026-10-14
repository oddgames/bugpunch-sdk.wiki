# Search.Tag

Find GameObjects by their Unity tag.

## Syntax

```csharp
// Shortcut (using static ODDGames.BugpunchSdk.ActionExecutor): Tag(string tag)
var player = Tag("Player");

// Chainable method on any Search: .Tag(string tag)
var primary = new Search().Type<Button>().Tag("PrimaryButton");
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tag` | string | Unity tag name — exact, case-sensitive match via `CompareTag` (no wildcards) |

## Examples

### Basic Tag Matching

```csharp
// Element tagged "Player"
await Click(Tag("Player"));

// Custom tag
await Click(Tag("InteractableUI"));

// Objects with no screen bounds (cameras, managers) need IncludeOffScreen()
var camera = await Find<Camera>(Tag("MainCamera").IncludeOffScreen());
```

### Finding Tagged UI Elements

```csharp
await Click(Tag("PrimaryButton"));

var important = await FindAll<RectTransform>(Tag("ImportantUI"));
```

## When to Use Tag

| Scenario | Recommendation |
|----------|----------------|
| Find unique/special elements | Use `Tag()` |
| Find by displayed text | Use `Text()` |
| Find by GameObject name | Use `Name()` |
| Find by component type | Use `Type<T>()` |

Tags are best for:
- Singleton elements (MainCamera, Player, etc.)
- Categorizing elements for batch operations
- Elements that need stable identifiers regardless of name/text changes

Common built-in tags: `Untagged` (default), `Respawn`, `Finish`, `EditorOnly`, `MainCamera`, `Player`, `GameController`.

## Chaining

```csharp
// Tagged element that's also a Button
await Click(Tag("PrimaryAction").Type<Button>());

// Tagged element in a specific region
await Click(Tag("MenuButton").InRegion(ScreenRegion.TopLeft));

// All tagged buttons that are interactable
var buttons = await FindAll<Button>(Tag("ActionButton").Interactable());
```

## Use Cases

### Batch Operations

```csharp
// Hide all tutorial highlights
var highlights = await FindAll<Image>(Tag("TutorialHighlight"));
foreach (var h in highlights)
{
    h.gameObject.SetActive(false);
}
```

### Testing

```csharp
// Find<T> fails the test if nothing matches (throwIfMissing defaults to true)
var submit = await Find<Button>(Tag("SubmitButton"));

// Probe without failing
var menu = await Find<RectTransform>(Tag("MainMenu"), throwIfMissing: false, seconds: 2f);
Assert.IsNotNull(menu);
```

## Limitations

- Tags must be exact matches (no wildcards, no `|`)
- Tags are case-sensitive
- Each GameObject can only have one tag
- Consider `Name()` patterns for more flexibility

## Alternative: Where with CompareTag

For multi-tag logic, use `Where`:

```csharp
await Click(
    Type<Button>().Where(go => go.CompareTag("Primary") || go.CompareTag("Default"))
);
```

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Modifiers]]
- [[Search Chaining]]
