# Search Chaining

Combine multiple search conditions to precisely target UI elements.

## Overview

Search conditions can be chained together using fluent syntax. All conditions must be satisfied for an element to match.

```csharp
// Chain multiple conditions
var element = await Find<Button>(
    Search.ByName("Submit*")
        .With<Button>(b => b.interactable)
        .HasParent("FormPanel")
);
```

## Available Chain Methods

| Method | Description |
|--------|-------------|
| `.With<T>(predicate)` | Filter by component condition |
| `.HasParent(search)` | Match if immediate parent matches |
| `.HasAncestor(search)` | Match if any ancestor matches |
| `.HasChild(search)` | Match if any immediate child matches |
| `.HasDescendant(search)` | Match if any descendant matches |
| `.IncludeInactive()` | Include `SetActive(false)` GameObjects |
| `.IncludeDisabled()` | Include disabled/non-interactable components |

## Hierarchy Methods

### HasParent

Match if the immediate parent matches:

```csharp
// Button with parent named "Toolbar"
await Click(
    Search.ByType<Button>()
        .HasParent("Toolbar")
);

// Using full Search for parent
await Click(
    Search.ByName("Button")
        .HasParent(Search.ByName("Panel").With<CanvasGroup>(cg => cg.interactable))
);
```

### HasAncestor

Match if any ancestor (parent, grandparent, etc.) matches:

```csharp
// Find buttons anywhere inside Settings hierarchy
var settingsButtons = await FindAll<Button>(
    Search.ByType<Button>()
        .HasAncestor("*Settings*")
);

// Button under any panel with specific tag
await Click(
    Search.ByText("Submit")
        .HasAncestor(Search.ByName("Form*"))
);
```

### HasChild

Match if any immediate child matches:

```csharp
// Find panel that has a Submit button
var panelWithSubmit = await Find<RectTransform>(
    Search.ByName("*Panel")
        .HasChild(Search.ByText("Submit"))
);

// Find container with specific child name
await Click(
    Search.ByType<VerticalLayoutGroup>()
        .HasChild("ImportantItem")
);
```

### HasDescendant

Match if any descendant (child, grandchild, etc.) matches:

```csharp
// Find panel that contains a Button somewhere inside
var panelWithButton = await Find<RectTransform>(
    Search.ByName("SettingsPanel")
        .HasDescendant(Search.ByType<Button>())
);

// Find form that has an error message
await Wait(
    Search.ByName("LoginForm")
        .HasDescendant(Search.ByText("*Error*"))
);
```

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

## Multiple Conditions

Chain multiple conditions for complex filtering:

```csharp
// Find a visible, interactable button in a specific panel
var button = await Find<Button>(
    Search.ByText("Play")
        .HasAncestor("MainMenu")
        .With<CanvasGroup>(cg => cg.alpha > 0)
        .With<Button>(b => b.interactable)
);

// Find input field in form that's empty
await TextInput(
    Search.ByType<TMP_InputField>()
        .HasParent("RegistrationForm")
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "test@example.com"
);
```

## Combining Search Types

Start with any search method, then chain:

```csharp
// ByName + hierarchy
Search.ByName("Button").HasParent("Panel")

// ByText + ancestor
Search.ByText("Submit").HasAncestor("*Form*")

// ByType + child check
Search.ByType<ScrollRect>().HasChild(Search.ByName("Content"))

// ByAdjacent + condition
Search.ByAdjacent("Email:").With<TMP_InputField>(f => f.interactable)

// Complex chain
Search.ByType<Button>()
    .HasAncestor("SettingsPanel")
    .HasChild(Search.ByText("Save"))
    .With<Button>(b => b.interactable)
```

## Practical Examples

### Disambiguating Similar Elements

```csharp
// Two panels both have "Title" - specify which by parent
await Click(Search.ByText("Title").HasParent("SettingsPanel"));
await Click(Search.ByText("Title").HasParent("ProfilePanel"));
```

### Finding Elements in Specific Context

```csharp
// Only click Submit if it's in the LoginForm
await Click(
    Search.ByText("Submit")
        .HasAncestor("LoginForm")
);
```

### Verifying Hierarchy Structure

```csharp
// Find panel that has both Header and Content children
var panel = await Find<RectTransform>(
    Search.ByName("*Panel")
        .HasChild("Header")
        .HasChild("Content")
);
```

### Form Validation

```csharp
// Submit only clickable when form is valid
await Wait(
    Search.ByText("Submit")
        .HasAncestor("Form")
        .With<Button>(b => b.interactable),
    seconds: 10
);
await Click("Submit");
```

### Finding Empty Fields

```csharp
// Find the first empty input field in registration form
var emptyField = await Find<TMP_InputField>(
    Search.ByType<TMP_InputField>()
        .HasAncestor("RegistrationForm")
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

## Order of Conditions

The framework evaluates conditions in this order:

1. Base search (ByName, ByText, etc.) finds candidates
2. Hierarchy conditions (HasParent, HasAncestor, etc.) filter by structure
3. `IncludeInactive` / `IncludeDisabled` filters by availability
4. `With<T>` predicates filter remaining candidates
5. First matching element is returned

## Related Pages

- [[Search Queries]]
- [[Availability Filtering]]
- [[Wait and Find]]
