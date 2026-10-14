# Search.Near

Order elements by their distance to a text label, closest first.

## Overview

`Near` is the loose cousin of `Adjacent`: it uses plain distance with no alignment penalty, and it doesn't restrict itself to interactables. Any on-screen element that isn't the label itself (or one of the label's ancestors/descendants) matches, and results are ordered by distance to the nearest matching label. Chain a type filter to say what you're looking for.

```csharp
// Button closest to the "Settings" label
await Click(Near("Settings").Type<Button>());

// Interactable control below "Options"
await Click(Near("Options", Direction.Below).Interactable());
```

## Syntax

```csharp
// Shortcut (using static ODDGames.BugpunchSdk.ActionExecutor)
Near(string textPattern, Direction? direction = null)

// Chainable method on any Search
new Search().Near(string textPattern, Direction? direction = null)
```

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `textPattern` | string | Label text pattern (supports `*` wildcards and `|` OR, case-insensitive) |
| `direction` | Direction? | Optional: only keep elements on that side of the label (`Right`, `Left`, `Below`, `Above`) |

## Examples

### Any Direction

```csharp
await Click(Near("Settings").Type<Button>());
var item = await Find<Button>(Near("Center Flag").Type<Button>());
```

### With a Direction

```csharp
await ClickSlider(Near("Audio Settings", Direction.Below).Type<Slider>(), 0.5f);
await TextInput(Near("Player:", Direction.Right).Type<TMP_InputField>(), "TestPlayer");
```

### Wildcard Patterns

```csharp
await ClickSlider(Near("*Volume*").Type<Slider>(), 0.8f);
```

## Near vs Adjacent

| Feature | `Near` | `Adjacent` |
|---------|--------|------------|
| Candidates | Any on-screen element (filter with `Type<T>()`/`Interactable()`) | Interactable `Selectable`s only |
| Distance | Centre-to-centre; edge-to-edge when a direction is given | Edge-to-edge plus 3× misalignment |
| Result | Every candidate, ordered closest first | Only the single best control per label |
| Direction | Optional | Defaults to `Right` |

Use `Near` for diagonal or loosely spaced layouts; use `Adjacent` for label/control rows and columns.

## How It Works

1. Finds every active `TMP_Text` / legacy `Text` matching the pattern with a non-empty screen rect.
2. For each candidate with non-empty screen bounds, computes the distance to every matching label it isn't related to (not the label, its ancestor, or its descendant):
   - no direction: between the two centres;
   - with a direction: between the facing edges, skipping labels the candidate's centre isn't on the requested side of.
3. Keeps the smallest distance; candidates with no qualifying label don't match.
4. Orders matches by that distance, closest first.

`Near` sets the search's ordering. A later `OrderBy…`/`Randomize` call replaces it, while `First()`/`Last()` keep it. Negating it with `Not.Near(...)` filters but does not order.

## Chaining

```csharp
await ClickSlider(Near("Volume").Type<Slider>().Interactable(), 0.75f);
```

## Related Pages

- [[Search.Adjacent]]
- [[Search Queries]]
- [[Search Chaining]]
