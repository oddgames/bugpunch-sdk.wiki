# Search Ordering & Selection

Control the order of results and select specific elements from the matches.

## Overview

When a search matches multiple elements, ordering and selection methods let you:
- Get the first or last match by screen position
- Skip or take a specific number of results
- Sort results by component values or screen position
- Randomize the order for exploratory testing

## Selection Methods

### First

Get the first matching element by screen position (top-to-bottom, left-to-right).

```csharp
// Click the first button on screen
await Click(Type<Button>().First());

// Get the first visible item
var first = await Find<RectTransform>(Name("Item*").Visible().First());
```

### Last

Get the last matching element by screen position.

```csharp
// Click the last button (bottom-right most)
await Click(Type<Button>().Last());

// Get the last item in a list
var last = await Find<RectTransform>(Name("ListItem*").Last());
```

### Skip

Skip the first N matching elements.

```csharp
// Skip first 2 buttons, click the third
await Click(Type<Button>().Skip(2).First());

// Get items starting from the 5th
var items = await FindAll<RectTransform>(Name("Item*").Skip(4));
```

### Take

Take only the first N matching elements.

```csharp
// Get first 3 buttons
var topThree = await FindAll<Button>(Type<Button>().Take(3));

// Click one of the first 5 items randomly
await Click(Name("Item*").Take(5).Randomize().First());
```

### Skip + Take (Pagination)

Combine for pagination-like behavior.

```csharp
// Get items 10-19 (page 2 of 10-item pages)
var page2 = await FindAll<RectTransform>(Name("Item*").Skip(10).Take(10));

// Get the 5th element specifically
var fifth = await Find<RectTransform>(Name("Item*").Skip(4).First());
```

## Ordering Methods

### OrderByPosition

Sort elements by their screen position (top-to-bottom, left-to-right).

```csharp
// Get all buttons sorted by screen position
var buttons = await FindAll<Button>(Type<Button>().OrderByPosition());

// This is the default ordering for First()/Last()
```

### OrderBy<T>

Sort elements by a component property value (ascending).

```csharp
// Get sliders sorted by their current value
var sliders = await FindAll<Slider>(
    Type<Slider>().OrderBy<Slider>(s => s.value)
);

// Get items sorted by their sibling index
var items = await FindAll<RectTransform>(
    Name("Item*").OrderBy<RectTransform>(r => r.GetSiblingIndex())
);
```

### OrderByDescending<T>

Sort elements by a component property value (descending).

```csharp
// Get sliders sorted by value, highest first
var sliders = await FindAll<Slider>(
    Type<Slider>().OrderByDescending<Slider>(s => s.value)
);

// Get largest elements first
var items = await FindAll<RectTransform>(
    Name("*Panel").OrderByDescending<RectTransform>(r => r.rect.width * r.rect.height)
);
```

### OrderByName

Sort elements alphabetically by their GameObject name (ascending).

```csharp
// Get buttons sorted alphabetically by name
var buttons = await FindAll<Button>(Type<Button>().OrderByName());

// Combined with First to get the alphabetically-first button
var first = await Find<Button>(Type<Button>().OrderByName().First());
```

### OrderByNameDescending

Sort elements alphabetically by their GameObject name (descending).

```csharp
// Get buttons sorted reverse-alphabetically by name
var buttons = await FindAll<Button>(Type<Button>().OrderByNameDescending());
```

### OrderByInstanceId

Sort elements by their Unity instance ID (ascending). Useful for deterministic ordering.

```csharp
// Get items in deterministic instance ID order
var items = await FindAll<Transform>(Name("Item*").OrderByInstanceId());
```

### OrderByInstanceIdDescending

Sort elements by their Unity instance ID (descending).

```csharp
// Get items in reverse instance ID order
var items = await FindAll<Transform>(Name("Item*").OrderByInstanceIdDescending());
```

### Randomize

Randomize the order of matching elements.

```csharp
// Click a random button
await Click(Type<Button>().Randomize().First());

// Get items in random order
var randomItems = await FindAll<RectTransform>(Name("Item*").Randomize());
```

Use with `SetRandomSeed()` for reproducible random behavior:

```csharp
SetRandomSeed(12345);
await Click(Type<Button>().Randomize().First()); // Same button every time with this seed
```

## Examples

### Testing Lists

```csharp
// Click items in order from top to bottom
var items = await FindAll<RectTransform>(Name("ListItem*").OrderByPosition());
foreach (var item in items)
{
    await Click(item);
    await Wait(0.5f);
}

// Click every other item
var allItems = await FindAll<RectTransform>(Name("Item*"));
for (int i = 0; i < allItems.Count; i += 2)
{
    await Click(allItems[i]);
}
```

### Finding Extremes

```csharp
// Find the slider with highest value
var maxSlider = await Find<Slider>(
    Type<Slider>().OrderByDescending<Slider>(s => s.value).First()
);

// Find the widest panel
var widest = await Find<RectTransform>(
    Name("*Panel").OrderByDescending<RectTransform>(r => r.rect.width).First()
);
```

### Random Exploration

```csharp
// Click 10 random buttons
for (int i = 0; i < 10; i++)
{
    await Click(Type<Button>().Interactable().Randomize().First());
    await Wait(0.5f);
}

// Deterministic random for reproducible tests
SetRandomSeed(42);
await Click(Type<Button>().Randomize().First()); // Always clicks same button
```

### Selecting Specific Items

```csharp
// Click the 3rd button
await Click(Type<Button>().Skip(2).First());

// Click the second-to-last item
await Click(Name("Item*").OrderByPosition().Skip(-2).First()); // Negative not supported, use:
var items = await FindAll<RectTransform>(Name("Item*"));
await Click(items[items.Count - 2]);
```

### Combining with Regions

```csharp
// Click first button in top half of screen
await Click(
    Type<Button>()
        .InRegion(0f, 0.5f, 1f, 1f)
        .First()
);

// Get last 3 visible items
var lastThree = await FindAll<RectTransform>(
    Name("Item*")
        .Visible()
        .OrderByPosition()
        .Take(3)
);
```

## Chaining Order

The order of chaining matters:

```csharp
// Filter first, then order, then select
await Click(
    Type<Button>()           // 1. Find all buttons
        .Interactable()      // 2. Filter to interactable ones
        .InRegion(ScreenRegion.Center)  // 3. Filter to center region
        .OrderByPosition()   // 4. Sort by position
        .Skip(1)             // 5. Skip first
        .First()             // 6. Take the next one
);
```

## Related Pages

- [[Search Queries]]
- [[Search.Spatial]]
- [[Search.Modifiers]]
- [[Search Chaining]]
