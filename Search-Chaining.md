# Search Chaining

Combine multiple search conditions to precisely target UI elements.

## Overview

Search conditions can be chained together using fluent syntax. All conditions must be satisfied for an element to match.

```csharp
// Chain multiple conditions
var element = await Find<Button>(
    Search.ByName("Submit*")
        .With<Button>(b => b.interactable)
        .IncludeInactive()
);
```

## Available Chain Methods

| Method | Description |
|--------|-------------|
| `.With<T>(predicate)` | Filter by component condition |
| `.IncludeInactive()` | Include `SetActive(false)` GameObjects |
| `.IncludeDisabled()` | Include disabled/non-interactable components |

## With<T> Predicate

Add custom conditions based on component state:

```csharp
// Button must be interactable
await Click(
    Search.ByText("Submit")
        .With<Button>(b => b.interactable)
);

// Slider must have value > 0.5
var slider = await Find<Slider>(
    Search.ByName("VolumeSlider")
        .With<Slider>(s => s.value > 0.5f)
);

// InputField must be empty
await TextInput(
    Search.ByAdjacent("Username:")
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "newuser"
);

// Toggle must be on
var enabledToggle = await Find<Toggle>(
    Search.ByText("Enable*")
        .With<Toggle>(t => t.isOn)
);
```

## Multiple With Conditions

Chain multiple `.With<T>()` calls for complex filtering:

```csharp
// Find a visible, interactable button with specific text
var button = await Find<Button>(
    Search.ByText("Play")
        .With<CanvasGroup>(cg => cg.alpha > 0)
        .With<Button>(b => b.interactable)
);
```

## Combining Search Types

Start with any search method, then chain:

```csharp
// ByName + condition
Search.ByName("Panel*").With<CanvasGroup>(cg => cg.interactable)

// ByText + inactive
Search.ByText("Loading...").IncludeInactive()

// ByType + condition
Search.ByType<Slider>().With<Slider>(s => s.value < 1f)

// ByAdjacent + condition
Search.ByAdjacent("Email:").With<TMP_InputField>(f => f.interactable)

// ByPath + disabled
Search.ByPath("Canvas/Form/*").IncludeDisabled()
```

## Practical Examples

### Form Validation

```csharp
// Submit only clickable when form is valid
await Wait(
    Search.ByText("Submit")
        .With<Button>(b => b.interactable),
    seconds: 10
);
await Click("Submit");
```

### Finding Empty Fields

```csharp
// Find the first empty input field
var emptyField = await Find<TMP_InputField>(
    Search.ByType<TMP_InputField>()
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text))
);
```

### Checking Hidden Elements

```csharp
// Verify modal exists but is hidden
var modal = await Find<RectTransform>(
    Search.ByName("ConfirmModal")
        .IncludeInactive()
);
Assert.IsFalse(modal.gameObject.activeInHierarchy);
```

### Waiting for State Change

```csharp
// Wait for button to become interactable
await Wait(
    Search.ByText("Continue")
        .With<Button>(b => b.interactable),
    seconds: 15
);
```

## Order of Conditions

The framework evaluates conditions in this order:

1. Base search (ByName, ByText, etc.) finds candidates
2. `IncludeInactive` / `IncludeDisabled` filters by availability
3. `With<T>` predicates filter remaining candidates
4. First matching element is returned

## Related Pages

- [[Search Queries]]
- [[Availability Filtering]]
- [[Wait and Find]]
