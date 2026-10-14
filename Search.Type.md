# Search.Type

Find GameObjects by their component type.

## Syntax

```csharp
// Shortcuts (using static ODDGames.BugpunchSdk.ActionExecutor)
Type<T>() where T : Component
Type(string typeName)

// Chainable methods on any Search
new Search().Type<T>()
new Search().Type(string typeName)
```

`Type<T>()` matches objects that have a `T` (or subclass) component directly on them. `Type(typeName)` matches if any component's short type name (e.g. `Button`, `TMP_InputField`) matches the pattern; wildcards and `|` work, case-insensitive.

## Examples

### Finding by Component Type

```csharp
var button = await Find<Button>(Type<Button>());
var slider = await Find<Slider>(Type<Slider>());
var input = await Find<TMP_InputField>(Type<TMP_InputField>());
```

### String-Based Type Matching

```csharp
// Useful for game types you can't reference from the test assembly
await Click(Type("*Button*"));
await Click(Type("TMP_*"));
await Click(Type("ShopItemView"));
```

### Finding All of a Type

```csharp
// FindAll<T> returns IEnumerable<T>
var buttons = (await FindAll<Button>(Type<Button>())).ToList();
Debug.Log($"Found {buttons.Count} buttons");
```

## Combining with Other Conditions

```csharp
// Interactable button
var activeButton = await Find<Button>(Type<Button>().Interactable());

// Slider with value > 0.5
var slider = await Find<Slider>(Type<Slider>().With<Slider>(s => s.value > 0.5f));

// Empty input field
var emptyInput = await Find<TMP_InputField>(
    Type<TMP_InputField>().With<TMP_InputField>(f => string.IsNullOrEmpty(f.text))
);

// First button by screen position (top-to-bottom, then left-to-right)
await Click(Type<Button>().First());

// Button in the center of the screen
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

### Checking Every Button Is Interactable

```csharp
var buttons = await FindAll<Button>(Type<Button>());
foreach (var button in buttons)
{
    Assert.IsTrue(button.interactable, $"Button {button.name} should be interactable");
}
```

### Typing into the First Input

```csharp
await TextInput(Type<TMP_InputField>().First(), "test input");
```

### Counting UI Elements

```csharp
var sliders = await FindAll<Slider>(Type<Slider>());
var toggles = await FindAll<Toggle>(Type<Toggle>());
Debug.Log($"Settings panel has {sliders.Count()} sliders and {toggles.Count()} toggles");
```

`FindAll` returns an empty sequence (it doesn't throw) when nothing matches within the timeout.

## Related Pages

- [[Search Queries]]
- [[Search.Name]]
- [[Search Chaining]]
