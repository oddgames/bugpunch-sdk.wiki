# Availability Filtering

Control whether searches include inactive GameObjects or disabled/non-interactable components.

## Default Behavior

By default, all search methods only find elements that are:
- **Active** - `GameObject.activeInHierarchy` is true
- **Enabled** - Component is enabled and interactable (CanvasGroup.interactable, etc.)

This matches what a real user can interact with.

## Including Inactive GameObjects

Use `IncludeInactive()` to find GameObjects that have `SetActive(false)`:

```csharp
// Find a hidden panel
var panel = await Find<RectTransform>(Name("HiddenPanel").IncludeInactive());

// Wait for an inactive element to exist (not necessarily visible)
await Wait(Name("LoadingScreen").IncludeInactive());
```

## Including Disabled Components

Use `IncludeDisabled()` to find components that are disabled or non-interactable:

```csharp
// Find a disabled button
var button = await Find<Button>(Name("SubmitButton").IncludeDisabled());

// Check if a button exists but is disabled
var disabledBtn = await Find<Button>(
    Text("Submit").IncludeDisabled(),
    required: false
);
if (disabledBtn != null && !disabledBtn.interactable)
{
    Debug.Log("Button exists but is disabled");
}
```

## Combining Filters

Chain both methods to find any matching element regardless of state:

```csharp
// Find element regardless of active/enabled state
var element = await Find<Transform>(
    Name("OptionalFeature")
        .IncludeInactive()
        .IncludeDisabled()
);
```

## What Counts as "Disabled"

The framework checks several conditions:

| Check | Description |
|-------|-------------|
| `Behaviour.enabled` | Component's enabled property |
| `CanvasGroup.interactable` | Parent CanvasGroup interactability |
| `CanvasGroup.alpha` | Parent CanvasGroup visibility (alpha > 0) |

## Use Cases

### Verifying Hidden Elements Exist

```csharp
// Verify a modal exists but is hidden
var modal = await Find<RectTransform>(
    Name("ConfirmationModal").IncludeInactive(),
    required: true
);
Assert.IsFalse(modal.gameObject.activeInHierarchy);
```

### Waiting for Element to Become Active

```csharp
// First verify element exists (even if inactive)
await Find<Transform>(Name("ResultPanel").IncludeInactive());

// Then wait for it to become active (default behavior)
await Wait(Name("ResultPanel"), seconds: 10);
```

### Testing Disabled States

```csharp
// Submit button should be disabled until form is valid
var submitBtn = await Find<Button>(
    Text("Submit").IncludeDisabled()
);
Assert.IsFalse(submitBtn.interactable, "Submit should be disabled");

// Fill form
await TextInput(Adjacent("Email:"), "test@example.com");

// Now button should be enabled (use default search)
await Wait(Text("Submit"), seconds: 5);
```

## Interactable Filter

Use `Interactable()` to explicitly require Selectable components to be interactable:

```csharp
// Find only interactable buttons (this is already the default)
await Click(Type<Button>().Interactable());

// Useful when combined with IncludeDisabled to filter afterward
var buttons = await FindAll<Button>(Type<Button>().IncludeDisabled());
var interactableButtons = buttons.Where(b => b.interactable).ToList();
```

## Migration from Availability Enum

If you're upgrading from an older version that used the `Availability` enum:

```csharp
// Old API (v1.0.22 and earlier):
await Find<T>(search, true, 10, Availability.Active | Availability.Enabled);
await Find<T>(search, true, 10, Availability.All);

// New API (v1.0.23+):
await Find<T>(search, true, 10);  // Default: active and enabled only
await Find<T>(search.IncludeInactive().IncludeDisabled(), true, 10);  // Include all
```

## Related Pages

- [[Search Queries]]
- [[Search.Modifiers]]
- [[Search Chaining]]
- [[Wait and Find]]
