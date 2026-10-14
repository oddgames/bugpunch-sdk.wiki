# Search Chaining

Combine multiple search conditions to precisely target UI elements.

## Overview

Every chainable method returns the same `Search`, so conditions stack fluently. An element matches only if **all** conditions match.

```csharp
var element = await Find<Button>(
    Name("Submit*")
        .With<Button>(b => b.interactable)
        .HasParent("FormPanel")
);
```

Start a chain from any shortcut (`Name`, `Text`, `Type<T>`, … via `using static ODDGames.BugpunchSdk.ActionExecutor`) or from `new Search()`.

## Available Chain Methods

| Method | Description |
|--------|-------------|
| `.Name` / `.Text` / `.Type` / `.Texture` / `.Path` / `.Tag` / `.Any` | Add another matching condition ([[Search Queries]]) |
| `.Adjacent(text, dir)` / `.Near(text, dir?)` | Position relative to a text label ([[Search.Adjacent]], [[Search.Near]]) |
| `.With<T>(predicate)` | Component condition |
| `.Where(predicate)` | GameObject condition |
| `.Interactable()` / `.Visible()` / `.RequiresReceiver(...)` | State and reachability ([[Search.Modifiers]], [[Search.Spatial]]) |
| `.HasParent` / `.HasAncestor` / `.HasChild` / `.HasDescendant` / `.HasSibling` | Hierarchy ([[Search.Hierarchy]]) |
| `.GetParent<T>()` / `.GetChild<T>()` | Has a component `T` above / below |
| `.InRegion(...)` | Screen region ([[Search.Spatial]]) |
| `.Not` | Negate the next condition |
| `.Or(search)` | Either search matches |
| `.IncludeInactive()` / `.IncludeOffScreen()` | Widen the candidate set ([[Availability Filtering]]) |
| `.First()` / `.Last()` / `.Skip(n)` / `.Take(n)` / `.OrderBy…` | Ordering and selection ([[Search.Ordering]]) |
| `.GetParent()` / `.GetChild(i)` / `.GetSibling(n)` | Return a relative instead of the match ([[Search.Hierarchy]]) |

## Hierarchy Methods

### HasParent

```csharp
// Button whose parent is named "Toolbar"
await Click(Type<Button>().HasParent("Toolbar"));

// Full Search for the parent
await Click(
    Name("Button").HasParent(Name("Panel").With<CanvasGroup>(cg => cg.interactable))
);
```

### HasAncestor

```csharp
var settingsButtons = await FindAll<Button>(Type<Button>().HasAncestor("*Settings*"));

await Click(Type<Button>().HasAncestor(Name("Form*")));
```

### HasChild

```csharp
// Panel with an immediate child showing "Submit"
var panelWithSubmit = await Find<RectTransform>(Name("*Panel").HasChild(Text("Submit")));

// Button by its text label
await Click(Type<Button>().HasChild(Text("Play")));

// Layout group with a child named "ImportantItem"
await Click(Type<VerticalLayoutGroup>().HasChild("ImportantItem"));
```

### HasDescendant

```csharp
var panelWithButton = await Find<RectTransform>(
    Name("SettingsPanel").HasDescendant(Type<Button>())
);

await WaitFor(Name("LoginForm").HasDescendant(Text("*Error*")));
```

## With&lt;T&gt; Predicate

```csharp
// Interactable button labelled "Submit"
await Click(Type<Button>().HasChild(Text("Submit")).With<Button>(b => b.interactable));

// Slider above 0.5
var slider = await Find<Slider>(Name("VolumeSlider").With<Slider>(s => s.value > 0.5f));

// Empty input next to a label
await TextInput(
    Adjacent("Username:").With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "newuser"
);
```

`With<T>` looks for `T` on the matched object only — elements without a `T` don't match.

## Multiple Conditions

```csharp
// Interactable Play button under MainMenu whose CanvasGroup is visible
var button = await Find<Button>(
    Type<Button>()
        .HasChild(Text("Play"))
        .HasAncestor("MainMenu")
        .Where(go =>
        {
            var group = go.GetComponentInParent<CanvasGroup>();
            return group == null || group.alpha > 0;
        })
        .Interactable()
);

// Empty input in a form
await TextInput(
    Type<TMP_InputField>()
        .HasParent("RegistrationForm")
        .With<TMP_InputField>(f => string.IsNullOrEmpty(f.text)),
    "test@example.com"
);
```

## Combining Search Types

```csharp
var a = Name("Button").HasParent("Panel");
var b = Text("Submit").HasAncestor("*Form*");
var c = Type<ScrollRect>().HasChild(Name("Content"));
var d = Adjacent("Email:").With<TMP_InputField>(f => f.interactable);
var e = Type<Button>()
    .HasAncestor("SettingsPanel")
    .HasChild(Text("Save"))
    .Interactable();
```

## Practical Examples

### Disambiguating Similar Elements

```csharp
await Click(Text("Title").HasParent("SettingsPanel"));
await Click(Text("Title").HasParent("ProfilePanel"));
```

### Form Validation

```csharp
// Wait up to 10 s for Submit to become clickable, then click it
var submit = Type<Button>().HasChild(Text("Submit")).HasAncestor("Form").Interactable();
await WaitFor(submit, 10f);
await Click(submit);
```

### Checking Hidden Elements

```csharp
var modal = await Find<RectTransform>(Name("ConfirmModal").IncludeInactive());
Assert.IsFalse(modal.gameObject.activeInHierarchy);
```

## Evaluation Order

- Conditions are tested in the order you chain them, stopping at the first that fails, so put cheap, selective ones (`Name`, `Type<T>`) before expensive ones (`HasDescendant`, `Any`, `Adjacent`).
- `IncludeInactive()` / `IncludeOffScreen()` are not conditions: they widen which objects are considered and can go anywhere in the chain.
- Ordering, `Skip`/`Take`/`First`/`Last` and navigation run after matching, in a fixed order — see [[Search.Ordering]].
- `Find` returns the first result once the result list has been stable for three frames.

## Related Pages

- [[Search Queries]]
- [[Availability Filtering]]
- [[Wait and Find]]
