# Search Ordering & Selection

Control the order of results and pick specific elements from the matches.

## Overview

When a search matches several elements, ordering and selection methods let you:
- Take the first or last match by screen position
- Skip or take a number of results
- Sort by component values, name, instance ID, or screen position

## How Post-Processing Runs

Matching happens first; then, regardless of the order you chain them in:

1. **Ordering** — the last `OrderBy…` / `Randomize` / `Near` call wins.
2. **Skip(n)**
3. **Take(n) / First() / Last()** — these share one count, so the last of them wins.
4. **Navigation** — `GetParent()` / `GetChild(i)` / `GetSibling(n)` (see [[Search.Hierarchy]]).

With no post-processing at all, results come back closest-first (UI by canvas sorting order, 3D by camera distance). As soon as you add any of the methods on this page, that default is dropped — so pair `Skip`/`Take` with an explicit ordering such as `OrderByPosition()` when the order matters.

## Selection Methods

### First / Last

The first or last match. If no ordering has been set, they order by screen position: top-to-bottom, then left-to-right.

```csharp
await Click(Type<Button>().First());      // top-left-most
await Click(Type<Button>().Last());       // bottom-right-most

var first = await Find<RectTransform>(Name("Item*").Visible().First());
```

### Skip

Skip the first N results.

```csharp
// Third button from the top
await Click(Type<Button>().OrderByPosition().Skip(2).First());

// Everything from the 5th item on
var items = await FindAll<RectTransform>(Name("Item*").OrderByPosition().Skip(4));
```

### Take

Keep only the first N results.

```csharp
var topThree = await FindAll<Button>(Type<Button>().OrderByPosition().Take(3));
```

### Skip + Take (Pagination)

```csharp
// Items 10-19
var page2 = await FindAll<RectTransform>(Name("Item*").OrderByPosition().Skip(10).Take(10));
```

Actions that act on one element also take an `index`, which is often simpler:

```csharp
await Click(Type<Button>().OrderByPosition(), index: 2);
```

## Ordering Methods

### OrderByPosition

Screen position: top-to-bottom, then left-to-right.

```csharp
var buttons = await FindAll<Button>(Type<Button>().OrderByPosition());
```

### OrderBy&lt;T&gt; / OrderByDescending&lt;T&gt;

Sort by a `float` computed from component `T`. Elements without a `T` go last.

```csharp
var sliders = await FindAll<Slider>(Type<Slider>().OrderBy<Slider>(s => s.value));

var items = await FindAll<RectTransform>(
    Name("Item*").OrderBy<RectTransform>(r => r.GetSiblingIndex())
);

var largest = await FindAll<RectTransform>(
    Name("*Panel").OrderByDescending<RectTransform>(r => r.rect.width * r.rect.height)
);
```

### OrderByName / OrderByNameDescending

Sort by GameObject name (ordinal, case-sensitive).

```csharp
var buttons = await FindAll<Button>(Type<Button>().OrderByName());
var alphaFirst = await Find<Button>(Type<Button>().OrderByName().First());
var reversed = await FindAll<Button>(Type<Button>().OrderByNameDescending());
```

### OrderByInstanceId / OrderByInstanceIdDescending

Sort by Unity instance ID — deterministic within a session.

```csharp
var items = await FindAll<Transform>(Name("Item*").OrderByInstanceId());
var itemsDesc = await FindAll<Transform>(Name("Item*").OrderByInstanceIdDescending());
```

### Randomize

Shuffle the results using `UnityEngine.Random` (seed it with `UnityEngine.Random.InitState`; `SetRandomSeed` does not affect it).

```csharp
var randomItems = await FindAll<RectTransform>(Name("Item*").Randomize());
```

`Find`/`FindAll` wait for the same results on three consecutive frames, and `Randomize` reshuffles every frame, so a randomized search with many matches can fail to settle and time out. To click a random element, prefer `RandomClick`, which picks once and is reproducible with `SetRandomSeed`:

```csharp
SetRandomSeed(42);
await RandomClick(Type<Button>().Interactable());
```

## Examples

### Testing Lists

```csharp
// Click each list item in screen order
var count = (await FindAll<RectTransform>(Name("ListItem*"))).Count();
for (int i = 0; i < count; i++)
{
    await Click(Name("ListItem*").OrderByPosition(), index: i);
    await Wait(0.5f);
}
```

### Finding Extremes

```csharp
var maxSlider = await Find<Slider>(
    Type<Slider>().OrderByDescending<Slider>(s => s.value).First()
);

var widest = await Find<RectTransform>(
    Name("*Panel").OrderByDescending<RectTransform>(r => r.rect.width).First()
);
```

### Combining with Regions

```csharp
// First button in the top half of the screen
await Click(Type<Button>().InRegion(0f, 0.5f, 1f, 1f).First());

// First three visible items
var firstThree = await FindAll<RectTransform>(
    Name("Item*").Visible().OrderByPosition().Take(3)
);
```

## Related Pages

- [[Search Queries]]
- [[Search.Spatial]]
- [[Search.Modifiers]]
- [[Search Chaining]]
