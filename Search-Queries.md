# Search Queries

The `Search` class provides a fluent API for finding UI elements in your scene. All search methods support wildcard patterns using `*`.

## Overview

```csharp
// Simple string search (implicit conversion to Search.ByText)
await Click("Play");

// Explicit search methods
await Click(Search.ByName("PlayButton"));
await Click(Search.ByText("Play Game"));
await Click(Search.ByType<Button>());
await Click(Search.ByAdjacent("Username:"));
await Click(Search.ByPath("*/Menu/Buttons/*"));
```

## Static Factory Methods

| Method | Description |
|--------|-------------|
| `Search.ByName(pattern)` | Match by GameObject name |
| `Search.ByText(pattern)` | Match by Text/TMP_Text content |
| `Search.ByType<T>()` | Match by component type |
| `Search.ByType(typeName)` | Match by component type name (string) |
| `Search.BySprite(pattern)` | Match by sprite name in Image/SpriteRenderer |
| `Search.ByPath(pattern)` | Match by hierarchy path |
| `Search.ByTag(tag)` | Match by GameObject tag |
| `Search.ByAdjacent(text, direction)` | Match interactable adjacent to text label |
| `Search.ByAny(pattern)` | Match name, text, sprite, or path |

## Wildcard Patterns

All pattern-based searches support `*` wildcards:

```csharp
// Prefix match
Search.ByName("btn_*")          // btn_play, btn_settings, etc.

// Suffix match
Search.ByName("*Button")        // PlayButton, SettingsButton, etc.

// Contains match
Search.ByText("*score*")        // "High score: 100", "Your score", etc.

// Multiple wildcards
Search.ByPath("*/Menu/*/Button")
```

## Implicit String Conversion

Strings are implicitly converted to `Search.ByText()`:

```csharp
// These are equivalent:
await Click("Play");
await Click(Search.ByText("Play"));
```

## Additional Search Methods

### BySprite

Find elements by their sprite name:

```csharp
// Find Image or SpriteRenderer by sprite name
await Click(Search.BySprite("icon_settings"));
await Click(Search.BySprite("*_selected"));
```

### ByTag

Find GameObjects by Unity tag:

```csharp
// Find by exact tag
await Click(Search.ByTag("Player"));
await Click(Search.ByTag("Enemy"));
```

### ByAny

Match against name, text, sprite, or path:

```csharp
// Find by any matching criteria
await Click(Search.ByAny("Settings"));  // Matches name OR text OR sprite OR path
```

## Chaining Methods

Combine multiple conditions:

```csharp
// Button named "Submit" with specific text
await Click(Search.ByName("Submit*").Text("Submit Form"));

// Toggle that's currently off
await Click(Search.ByType<Toggle>().With<Toggle>(t => !t.isOn));

// Button in specific parent
await Click(Search.ByText("OK").HasParent("DialogPanel"));
```

See [[Search Chaining]] for more details.

## Negation with Not

Negate conditions using the `Not` property:

```csharp
// Find button NOT in settings panel
await Click(
    Search.ByType<Button>()
        .Not.HasAncestor("SettingsPanel")
);

// Find slider that is NOT at max value
var slider = await Find<Slider>(
    Search.ByType<Slider>()
        .Not.With<Slider>(s => s.value >= 1f)
);
```

## Custom Predicates

Use `With` for custom GameObject-level conditions:

```csharp
// Custom condition on GameObject
await Click(
    Search.ByType<Button>()
        .With(go => go.layer == LayerMask.NameToLayer("UI"))
);

// Component predicate (typed)
await Click(
    Search.ByType<Button>()
        .With<Button>(b => b.interactable)
);
```

## Availability Filtering

By default, searches only find active and enabled elements. Use chainable methods to change this:

```csharp
// Include inactive GameObjects
await Find<Button>(Search.ByName("HiddenButton").IncludeInactive());

// Include disabled (interactable=false) components
await Find<Button>(Search.ByName("DisabledButton").IncludeDisabled());

// Include both
await Find<Button>(Search.ByName("Button").IncludeInactive().IncludeDisabled());
```

See [[Availability Filtering]] for more details.

## Related Pages

- [[Search.ByName]]
- [[Search.ByText]]
- [[Search.ByType]]
- [[Search.ByAdjacent]]
- [[Search.ByPath]]
- [[Search Chaining]]
- [[Availability Filtering]]
