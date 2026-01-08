# Search.ByType

Find GameObjects by their component type.

## Syntax

```csharp
Search.ByType<T>() where T : Component
```

## Examples

### Finding by Component Type

```csharp
// Find any Button in the scene
var button = await Find<Button>(Search.ByType<Button>());

// Find any Slider
var slider = await Find<Slider>(Search.ByType<Slider>());

// Find any InputField
var input = await Find<TMP_InputField>(Search.ByType<TMP_InputField>());
```

### Finding All of a Type

```csharp
// Get all buttons in the scene
var buttons = await FindAll<Button>(Search.ByType<Button>());
Debug.Log($"Found {buttons.Count} buttons");

// Get all toggles
var toggles = await FindAll<Toggle>(Search.ByType<Toggle>());
```

## Combining with Other Conditions

`ByType` is most useful when combined with additional filters:

```csharp
// Find a Button that's interactable
var activeButton = await Find<Button>(
    Search.ByType<Button>()
        .With<Button>(b => b.interactable)
);

// Find a Slider with value > 0.5
var slider = await Find<Slider>(
    Search.ByType<Slider>()
        .With<Slider>(s => s.value > 0.5f)
);

// Find an empty InputField
var emptyInput = await Find<TMP_InputField>(
    Search.ByType<TMP_InputField>()
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text))
);
```

## When to Use ByType

| Scenario | Recommendation |
|----------|----------------|
| Find a specific named element | Use `ByName` or `ByText` |
| Find any element of a type | Use `ByType<T>()` |
| Find element by type with condition | Use `ByType<T>().With<T>(...)` |
| Find form field by label | Use `ByAdjacent` |

## Use Cases

### Testing All Buttons Are Clickable

```csharp
var buttons = await FindAll<Button>(Search.ByType<Button>());
foreach (var button in buttons)
{
    Assert.IsTrue(button.interactable, $"Button {button.name} should be interactable");
}
```

### Finding First Available Input

```csharp
// Click the first available input field
var input = await Find<TMP_InputField>(Search.ByType<TMP_InputField>());
await Click(Search.ByType<TMP_InputField>());
await TextInput(Search.ByType<TMP_InputField>(), "test input");
```

### Counting UI Elements

```csharp
var sliders = await FindAll<Slider>(Search.ByType<Slider>());
var toggles = await FindAll<Toggle>(Search.ByType<Toggle>());
Debug.Log($"Settings panel has {sliders.Count} sliders and {toggles.Count} toggles");
```

## Related Pages

- [[Search Queries]]
- [[Search.ByName]]
- [[Search Chaining]]
