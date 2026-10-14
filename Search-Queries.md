# Search Queries

The `Search` class (namespace `ODDGames.BugpunchSdk`) is a fluent builder for finding GameObjects in your scene. Every condition you chain must match (AND), and all string patterns support `*` wildcards and `|` alternatives.

## Overview

With `using static ODDGames.BugpunchSdk.ActionExecutor;` the query factories are available as bare helpers:

```csharp
await Click(Text("Play Game"));                  // By visible text
await Click(Name("PlayButton"));                 // By GameObject name
await Click(Type<Button>());                     // By component type
await TextInput(Adjacent("Username:"), "bob");   // By adjacent label
await Click(Name("btn_*").Type<Button>());       // Chained conditions
```

You can also start from `new Search()` and chain the same methods. `new Search("Play")` is shorthand for `new Search().Text("Play")`:

```csharp
await Click(new Search().Name("PlayButton"));
await Click(new Search().Text("Play Game"));
await Click(new Search("Play Game"));
```

Actions take a `Search` — there is no implicit conversion from `string`, so write `Click(Text("Play"))`, not `Click("Play")`.

Static path access to game state goes through `Search.Reflect` (or the `Reflect` shortcut):

```csharp
var health = Search.Reflect("Player.Instance.Health").GetValue<float>();
```

## Query Factories

Each shortcut is equivalent to `new Search().<Method>(...)`:

| Shortcut | Matches |
|----------|---------|
| `Name(pattern)` | GameObject name |
| `Text(pattern)` | `TMP_Text` / legacy `Text` content on the object itself |
| `Type<T>()` | Objects with a component of type `T` |
| `Type(typeName)` | Objects with a component whose type name matches (wildcards allowed) |
| `Texture(pattern)` | Sprite / texture names on the object or its children |
| `Path(pattern)` | Full hierarchy path (`/Canvas/Panel/Button`) |
| `Tag(tag)` | Unity tag (exact, case-sensitive) |
| `Any(pattern)` | Name, text, texture, or path |
| `Adjacent(text, direction)` | The interactable best aligned next to a text label |
| `Near(text, direction?)` | Elements ordered by distance to a text label |
| `Reflect(path)` | A static path resolved through reflection (not a scene search) |

The shortcuts take only the pattern. `Name` and `Text` also accept `ignoreCase` when called as chained methods, e.g. `new Search().Name("Play", ignoreCase: false)`.

## Patterns

Matching is against the whole string, case-insensitive by default:

```csharp
var prefix   = Name("btn_*");            // btn_play, btn_settings
var suffix   = Name("*Button");          // PlayButton, SettingsButton
var contains = Text("*score*");          // "High score: 100"
var anyOf    = Text("OK|Okay|Confirm");  // any of the alternatives
var mixed    = Text("*Yes*|*OK*");       // wildcards inside alternatives
```

`*` matches any run of characters, including `/` in paths. Without a `*`, a pattern must equal the value exactly (ignoring case). An empty pattern never matches.

## What a Search Finds by Default

- **Active objects only** — add `.IncludeInactive()` to search `SetActive(false)` objects too.
- **On-screen objects only** — the object's screen bounds (from its `RectTransform`, enabled `Renderer`, or enabled `Collider`) must be non-empty and overlap the screen. Objects with none of those (empty GameObjects, cameras, managers) are skipped unless you add `.IncludeOffScreen()`.
- **Interactable state is not checked** — a `Button` with `interactable = false` still matches. Add `.Interactable()` to require it.
- **Ordering** — results are ordered closest-first: UI by canvas sorting order (later siblings first), 3D objects by distance from `Camera.main`. Any ordering/selection modifier replaces this (see [[Search.Ordering]]).
- **Stability** — `Find` waits until the same matches have been returned for three consecutive frames, so mid-animation layouts settle before you act.

See [[Availability Filtering]].

## Running a Search

Most of the time you hand a `Search` to an action (`Click`, `TextInput`, `Find<T>`, `WaitFor`, …). You can also run it directly:

```csharp
var search = Name("PlayButton");

GameObject go = await search.Find();                    // null if nothing matched in time
GameObject second = await search.Find(5f, index: 1);    // second match, 5 s timeout
var all = await search.FindAll(2f);                     // List<GameObject>, empty if none
bool exists = await search.Exists(1f);
SearchValidation check = await search.Validate(1f);     // check.Count, check.MatchedNames, check.Message
Vector2 screenPos = await search.GetScreenPosition();   // throws TimeoutException if not found
bool matches = search.Matches(go);                      // test one object, no waiting
```

## Chaining

```csharp
// Named button with specific text on a child
await Click(Name("Submit*").HasChild(Text("Submit Form")));

// Toggle that's currently off
await Click(Type<Toggle>().With<Toggle>(t => !t.isOn));

// Button whose parent is DialogPanel
await Click(Type<Button>().HasParent("DialogPanel"));
```

See [[Search Chaining]], [[Search.Hierarchy]] and [[Search.Modifiers]].

## Negation with Not

`Not` negates the next condition only:

```csharp
// Button NOT inside the settings panel
await Click(Type<Button>().Not.HasAncestor("SettingsPanel"));

// Slider that is NOT at max value
var slider = await Find<Slider>(
    Type<Slider>().Not.With<Slider>(s => s.value >= 1f)
);
```

## Custom Predicates

```csharp
// GameObject-level condition
await Click(Type<Button>().Where(go => go.layer == LayerMask.NameToLayer("UI")));

// Typed component condition
await Click(Type<Button>().With<Button>(b => b.interactable));
```

## Static Path Access

`Search.Reflect()` resolves a dot-separated path to a live value via reflection instead of searching the scene:

```csharp
var health = Search.Reflect("Player.Instance.Health").GetValue<float>();
var maxHealth = Search.Reflect("Player.Instance.DamageController").Property("MaxHealth").GetValue<float>();

Assert.IsTrue(Search.Reflect("GameManager.Instance.IsReady").GetValue<bool>());

foreach (var item in Search.Reflect("Inventory.Items"))
{
    var itemName = item.Property("Name").GetValue<string>();
}
```

See [[Reflection Access]], [[Indexers]] and [[Assertions]].

## Related Pages

- [[Search.Name]]
- [[Search.Text]]
- [[Search.Type]]
- [[Search.Adjacent]]
- [[Search.Path]]
- [[Search Chaining]]
- [[Availability Filtering]]
- [[Assertions]]
