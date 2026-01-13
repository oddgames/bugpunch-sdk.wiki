# Search Modifiers

Modify search behavior with predicates, negation, and availability filters.

## Overview

Modifiers let you:
- Filter by component property values
- Filter by custom GameObject conditions
- Negate conditions
- Combine searches with OR logic
- Include inactive or disabled elements

## Predicate Filters

### With<T>

Filter elements by a component property using a predicate.

```csharp
// Find sliders with value > 0.5
await Click(Type<Slider>().With<Slider>(s => s.value > 0.5f));

// Find empty input fields
await TextInput(
    Type<TMP_InputField>().With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "new value"
);

// Find toggles that are on
await Click(Type<Toggle>().With<Toggle>(t => t.isOn));

// Find buttons that are interactable
await Click(Type<Button>().With<Button>(b => b.interactable));
```

### Where

Filter elements by a GameObject predicate.

```csharp
// Find active GameObjects
await Click(Name("Item*").Where(go => go.activeInHierarchy));

// Find elements with specific tag
await Click(Type<Button>().Where(go => go.CompareTag("Important")));

// Find elements by layer
await Click(Name("*").Where(go => go.layer == LayerMask.NameToLayer("UI")));
```

### Interactable

Filter to only `Selectable` components that are currently interactable.

```csharp
// Find only interactable buttons
await Click(Type<Button>().Interactable());

// Find interactable sliders
await ClickSlider(Type<Slider>().Interactable().First(), 0.5f);

// This is equivalent to:
await Click(Type<Button>().With<Button>(b => b.interactable && b.IsInteractable()));
```

## Negation

### Not

Negate the next condition in the chain.

```csharp
// Find buttons NOT inside "DisabledPanel"
await Click(Type<Button>().Not.HasAncestor("DisabledPanel"));

// Find items NOT in the top region
await Click(Name("Item*").Not.InRegion(ScreenRegion.TopCenter));

// Find elements NOT matching a name pattern
await Click(Type<Button>().Not.Name("*Cancel*"));
```

**Note:** `Not` only negates the immediately following condition:

```csharp
// NOT HasAncestor, but IS Interactable
await Click(Type<Button>().Not.HasAncestor("Disabled").Interactable());

// To negate multiple conditions, chain multiple Not:
await Click(Type<Button>().Not.HasAncestor("Panel1").Not.HasAncestor("Panel2"));
```

## Combining Searches

### Or

Combine two searches with OR logic.

```csharp
// Find "OK" button OR "Confirm" button
await Click(Name("OK").Or(Name("Confirm")));

// Find elements matching either text
await Click(Text("Yes").Or(Text("Accept")));

// Complex OR combinations
await Click(
    Type<Button>().HasAncestor("Panel1")
        .Or(Type<Button>().HasAncestor("Panel2"))
);
```

**Note:** For simple text/name alternatives, use the `|` pattern syntax instead:

```csharp
// Simpler alternative using | pattern
await Click(Text("OK|Confirm|Yes"));
await Click(Name("Button*|Btn*"));
```

## Availability Filters

### IncludeInactive

Include GameObjects that are inactive (`gameObject.activeSelf == false`).

```csharp
// Find panel even if it's inactive
var panel = await Find<RectTransform>(Name("HiddenPanel").IncludeInactive());

// Find all items including inactive ones
var allItems = await FindAll<RectTransform>(Name("Item*").IncludeInactive());
```

By default, searches only return active GameObjects.

### IncludeDisabled

Include `Selectable` components that are disabled (`interactable == false`).

```csharp
// Find button even if it's not interactable
var button = await Find<Button>(Name("SubmitButton").IncludeDisabled());

// Find all sliders including disabled ones
var sliders = await FindAll<Slider>(Type<Slider>().IncludeDisabled());
```

By default, searches only return enabled/interactable Selectables.

### Combining Availability Filters

```csharp
// Find everything - active or not, enabled or not
var all = await FindAll<Button>(
    Type<Button>()
        .IncludeInactive()
        .IncludeDisabled()
);
```

## Examples

### Form Validation

```csharp
// Find the first empty required field
var emptyField = await Find<TMP_InputField>(
    Type<TMP_InputField>()
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text))
        .First()
);

// Find submit button only when it's interactable
await Click(Name("Submit").Interactable());
```

### Conditional UI

```csharp
// Click any visible confirmation button
await Click(
    Text("OK|Confirm|Yes|Accept")
        .Visible()
        .Interactable()
        .First()
);

// Find settings that aren't in the "Advanced" section
await Click(
    Type<Toggle>()
        .Not.HasAncestor("AdvancedSettings")
        .First()
);
```

### Testing Disabled States

```csharp
// Verify button exists but is disabled
var button = await Find<Button>(Name("SubmitButton").IncludeDisabled());
Assert.IsFalse(button.interactable, "Submit should be disabled when form is empty");

// Find and check all disabled buttons
var disabledButtons = await FindAll<Button>(
    Type<Button>()
        .IncludeDisabled()
        .With<Button>(b => !b.interactable)
);
```

### Finding Hidden Panels

```csharp
// Find inactive panels for later activation
var hiddenPanels = await FindAll<RectTransform>(
    Name("*Panel").IncludeInactive().Where(go => !go.activeSelf)
);

// Activate a hidden panel
var panel = await Find<RectTransform>(Name("SettingsPanel").IncludeInactive());
panel.gameObject.SetActive(true);
```

### Complex Filters

```csharp
// Find sliders in settings with value below 50%, not in disabled section
var lowSliders = await FindAll<Slider>(
    Type<Slider>()
        .HasAncestor("Settings")
        .Not.HasAncestor("DisabledSection")
        .With<Slider>(s => s.value < 0.5f)
        .Interactable()
);

// Find any clickable element that's not a close/cancel button
await Click(
    Type<Button>()
        .Interactable()
        .Not.Name("*Close*")
        .Not.Name("*Cancel*")
        .Not.Text("X")
        .Randomize()
        .First()
);
```

## Related Pages

- [[Search Queries]]
- [[Search.Hierarchy]]
- [[Search.Ordering]]
- [[Search Chaining]]
- [[Availability Filtering]]
