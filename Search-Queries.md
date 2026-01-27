# Search Queries

The `Search` class provides a fluent API for finding UI elements in your scene. All search methods support wildcard patterns using `*`.

## Overview

Inside `UITestBehaviour`, use protected helper methods directly:

```csharp
// Helper methods available in UITestBehaviour
await Click("Play");                             // String = Text search
await Click(Text("Play Game"));                  // By visible text
await Click(Name("PlayButton"));                 // By GameObject name
await Click(Type<Button>());                     // By component type
await Click(Adjacent("Username:"));              // By adjacent label
await Click(Name("btn_*").Type<Button>());       // Chained conditions
```

From anywhere else, use `new Search()`:

```csharp
// Create Search instances manually
await Click(new Search().Name("PlayButton"));
await Click(new Search().Text("Play Game"));
await Click(new Search().Type<Button>());
```

Static path access (works anywhere):

```csharp
var health = Search.Reflect("Player.Instance.Health").FloatValue;
```

## Search Methods

| Method | Description |
|--------|-------------|
| `Name(pattern)` | Match by GameObject name |
| `Text(pattern)` | Match by Text/TMP_Text content |
| `Type<T>()` | Match by component type |
| `Type(typeName)` | Match by component type name (string) |
| `Sprite(pattern)` | Match by sprite name in Image/SpriteRenderer |
| `Path(pattern)` | Match by hierarchy path |
| `Tag(tag)` | Match by GameObject tag |
| `Adjacent(text, direction)` | Match interactable adjacent to text label |
| `Any(pattern)` | Match name, text, sprite, or path |

## Static Factory Methods

| Method | Description |
|--------|-------------|
| `Search.Reflect(path)` | Access static fields/properties via reflection |

## Wildcard Patterns

All pattern-based searches support `*` wildcards:

```csharp
// Prefix match
new Search().Name("btn_*")          // btn_play, btn_settings, etc.

// Suffix match
new Search().Name("*Button")        // PlayButton, SettingsButton, etc.

// Contains match
new Search().Text("*score*")        // "High score: 100", "Your score", etc.

// Multiple wildcards
new Search().Path("*/Menu/*/Button")
```

## Implicit String Conversion

Strings are implicitly converted to Text search:

```csharp
// These are equivalent:
await Click("Play");
await Click(new Search().Text("Play"));
```

## Additional Search Methods

### Sprite

Find elements by their sprite name:

```csharp
// Find Image or SpriteRenderer by sprite name
await Click(new Search().Sprite("icon_settings"));
await Click(new Search().Sprite("*_selected"));
```

### Tag

Find GameObjects by Unity tag:

```csharp
// Find by exact tag
await Click(new Search().Tag("Player"));
await Click(new Search().Tag("Enemy"));
```

### Any

Match against name, text, sprite, or path:

```csharp
// Find by any matching criteria
await Click(new Search().Any("Settings"));  // Matches name OR text OR sprite OR path
```

## Chaining Methods

Combine multiple conditions:

```csharp
// Button named "Submit" with specific text
await Click(new Search().Name("Submit*").Text("Submit Form"));

// Toggle that's currently off
await Click(new Search().Type<Toggle>().With<Toggle>(t => !t.isOn));

// Button in specific parent
await Click(new Search().Text("OK").HasParent("DialogPanel"));
```

See [[Search Chaining]] for more details.

## Negation with Not

Negate conditions using the `Not` property:

```csharp
// Find button NOT in settings panel
await Click(
    new Search().Type<Button>()
        .Not.HasAncestor("SettingsPanel")
);

// Find slider that is NOT at max value
var slider = await Find<Slider>(
    new Search().Type<Slider>()
        .Not.With<Slider>(s => s.value >= 1f)
);
```

## Custom Predicates

Use `With` for custom GameObject-level conditions:

```csharp
// Custom condition on GameObject
await Click(
    new Search().Type<Button>()
        .With(go => go.layer == LayerMask.NameToLayer("UI"))
);

// Component predicate (typed)
await Click(
    new Search().Type<Button>()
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

## Static Path Access

`Search.Reflect()` creates a Search from a static path, allowing access to game state via reflection:

```csharp
// Access static values
var health = Search.Reflect("Player.Instance.Health").FloatValue;
var name = Search.Reflect("Player.Instance.Name").StringValue;

// Navigate nested properties
var maxHealth = Search.Reflect("Player.Instance.DamageController").Property("MaxHealth").FloatValue;

// Use with NUnit assertions
Assert.IsTrue(Search.Reflect("GameManager.Instance.IsReady").BoolValue);
Assert.Greater(Search.Reflect("Player.Instance.Score").Value, 0);

// Iterate arrays
foreach (var item in Search.Reflect("Inventory.Items"))
{
    var itemName = item.Property("Name").StringValue;
}
```

See [[Assertions]] for more details on static path assertions.

## Related Pages

- [[Search.Name]]
- [[Search.Text]]
- [[Search.Type]]
- [[Search.Adjacent]]
- [[Search.Path]]
- [[Search Chaining]]
- [[Availability Filtering]]
- [[Assertions]]
