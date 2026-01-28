# Search.Type

Find GameObjects by their component type.

> **Note**: In v1.0.29+, the `By` prefix was removed. Use `Type<T>()` instead of `ByType<T>()`.

## Syntax

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

Search.Type<T>() where T : Component

// Or using the static helper from ActionExecutor:
Type<T>()

// String-based type name matching:
Type(string typeName)
```

## Examples

### Finding by Component Type

```csharp
// Find any Button in the scene
var button = await Find<Button>(Type<Button>());

// Find any Slider
var slider = await Find<Slider>(Type<Slider>());

// Find any InputField
var input = await Find<TMP_InputField>(Type<TMP_InputField>());
```

### String-Based Type Matching

```csharp
// Match by type name (supports wildcards)
await Click(Type("*Button*"));
await Click(Type("TMP_*"));
```

### Finding All of a Type

```csharp
// Get all buttons in the scene
var buttons = await FindAll<Button>(Type<Button>());
Debug.Log($"Found {buttons.Count} buttons");

// Get all toggles
var toggles = await FindAll<Toggle>(Type<Toggle>());
```

## Combining with Other Conditions

`Type` is most useful when combined with additional filters:

```csharp
// Find a Button that's interactable
var activeButton = await Find<Button>(
    Type<Button>()
        .With<Button>(b => b.interactable)
);

// Find a Slider with value > 0.5
var slider = await Find<Slider>(
    Type<Slider>()
        .With<Slider>(s => s.value > 0.5f)
);

// Find an empty InputField
var emptyInput = await Find<TMP_InputField>(
    Type<TMP_InputField>()
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text))
);

// Find first button by screen position
await Click(Type<Button>().First());

// Find button in specific region
await Click(Type<Button>().InRegion(ScreenRegion.Center));
```

## When to Use Type

| Scenario | Recommendation |
|----------|----------------|
| Find a specific named element | Use `Name` or `Text` |
| Find any element of a type | Use `Type<T>()` |
| Find element by type with condition | Use `Type<T>().With<T>(...)` |
| Find form field by label | Use `Adjacent` |

## Use Cases

### Testing All Buttons Are Clickable

```csharp
var buttons = await FindAll<Button>(Type<Button>());
foreach (var button in buttons)
{
    Assert.IsTrue(button.interactable, $"Button {button.name} should be interactable");
}
```

### Finding First Available Input

```csharp
// Click the first input field (by screen position)
await Click(Type<TMP_InputField>().First());
await TextInput(Type<TMP_InputField>().First(), "test input");
```

### Counting UI Elements

```csharp
var sliders = await FindAll<Slider>(Type<Slider>());
var toggles = await FindAll<Toggle>(Type<Toggle>());
Debug.Log($"Settings panel has {sliders.Count} sliders and {toggles.Count} toggles");
```

## Migration from v1.0.23

```csharp
// Old API (deprecated)
Search.ByType<Button>()

// New API (v1.0.29+)
Type<Button>()
```

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search Chaining]]
