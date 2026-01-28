# Search.Tag

Find GameObjects by their Unity tag.

## Syntax

```csharp
Search.Tag(string tag)

// Or using the static helper from ActionExecutor:
using static ODDGames.UIAutomation.ActionExecutor;

Tag(string tag)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `tag` | string | Unity tag name (exact match, case-sensitive) |

## Examples

### Basic Tag Matching

```csharp
// Find element with "Player" tag
await Click(Tag("Player"));

// Find element with "MainCamera" tag
var camera = await Find<Camera>(Tag("MainCamera"));

// Find element with custom tag
await Click(Tag("InteractableUI"));
```

### Finding Tagged UI Elements

```csharp
// Click the primary action button (tagged as "PrimaryButton")
await Click(Tag("PrimaryButton"));

// Find all important UI elements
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

## Setting Tags in Unity

1. Select GameObject in Hierarchy
2. In Inspector, click the Tag dropdown
3. Select existing tag or click "Add Tag..." to create new ones

Common built-in tags:
- `Untagged` (default)
- `Respawn`
- `Finish`
- `EditorOnly`
- `MainCamera`
- `Player`
- `GameController`

## Chaining

Combine with other search conditions:

```csharp
// Find tagged element that's also a Button
await Click(Tag("PrimaryAction").Type<Button>());

// Find tagged element in specific region
await Click(Tag("MenuButton").InRegion(ScreenRegion.TopLeft));

// Find all tagged buttons that are interactable
var buttons = await FindAll<Button>(
    Tag("ActionButton").Interactable()
);
```

## Use Cases

### Finding Special UI Elements

```csharp
// Primary/default button in dialogs
await Click(Tag("DefaultButton"));

// Cancel/close buttons
await Click(Tag("CancelButton"));

// Submit/confirm buttons
await Click(Tag("ConfirmButton"));
```

### Batch Operations

```csharp
// Disable all tutorial highlights
var highlights = await FindAll<Image>(Tag("TutorialHighlight"));
foreach (var h in highlights)
{
    h.gameObject.SetActive(false);
}

// Find all interactable tagged elements
var interactables = await FindAll<Selectable>(Tag("Interactable").Interactable());
```

### Testing

```csharp
// Verify tagged element exists
Assert.IsNotNull(await Find<Button>(Tag("SubmitButton")));

// Verify tagged element is in correct position
var menu = await Find<RectTransform>(Tag("MainMenu"));
Assert.IsTrue(menu.gameObject.activeInHierarchy);
```

## Limitations

- Tags must be exact matches (no wildcards)
- Tags are case-sensitive
- Each GameObject can only have one tag
- Consider using `Name()` patterns for more flexibility

## Alternative: Where with CompareTag

For more complex tag logic, use `Where`:

```csharp
// Equivalent to Tag("Player")
await Click(Type<Button>().Where(go => go.CompareTag("Player")));

// Multiple tags (OR logic)
await Click(
    Type<Button>().Where(go =>
        go.CompareTag("Primary") || go.CompareTag("Default")
    )
);
```

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search.Modifiers]]
- [[Search Chaining]]
