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
| `Search.ByType(typeName)` | Match by component type name |
| `Search.BySprite(pattern)` | Match by sprite name in Image/SpriteRenderer |
| `Search.ByPath(pattern)` | Match by hierarchy path |
| `Search.ByTag(tag)` | Match by GameObject tag |
| `Search.ByAdjacent(text, direction)` | Match interactable adjacent to text label |
| `Search.ByAny(pattern)` | Match name, text, sprite, or path |
| `Search.Where(predicate)` | Match by custom predicate |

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
