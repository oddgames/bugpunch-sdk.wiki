# Drag Actions

Methods for dragging elements, scrolling, and drag-and-drop operations.

## Setup

```csharp
using static ODDGames.BugpunchSdk.ActionExecutor;
```

## Hold Before Drag

Every drag presses, holds at the start position for `holdTime` seconds (default **0.05 s**), then moves to the end position over `duration` seconds (default **0.15 s**). Raise `holdTime` for elements that need a long-press to start dragging:

```csharp
// Default: 0.05s hold, 0.15s drag
await Drag(Name("DraggableItem"), new Vector2(200, 0));

// No hold
await Drag(Name("Handle"), new Vector2(100, 0), holdTime: 0f);

// Long-press-to-drag elements
await Drag(Name("LongPressItem"), new Vector2(100, 0), holdTime: 1.0f);
```

## Drag

Drag an element by a pixel offset:

```csharp
// Drag element 200 pixels to the right
await Drag(Name("DraggableItem"), new Vector2(200, 0));

// Drag element down
await Drag(Name("ScrollContent"), new Vector2(0, -100));

// Slower drag with the right mouse button
await Drag(Name("CameraPad"), new Vector2(100, 0), duration: 1.0f, button: PointerButton.Right);
```

### Drag Overloads

```csharp
// From an element's centre
await Drag(Search search, Vector2 direction, float duration = 0.15f, float searchTime = -1f, int index = 0, float holdTime = 0.05f, PointerButton button = PointerButton.Left);

// From the screen centre
await Drag(Vector2 direction, float duration = 0.15f, float holdTime = 0.05f, bool requireReceivers = false);

// Between two pixel positions
await DragFromTo(Vector2 startPosition, Vector2 endPosition, float duration = 0.15f, float holdTime = 0.05f, PointerButton button = PointerButton.Left, bool requireReceivers = false);
```

## DragTo

Drag one element onto another:

```csharp
// Drag item to drop zone
await DragTo(Name("InventoryItem"), Name("EquipmentSlot"));

// Custom timing
await DragTo(
    Name("DraggableCard"),
    Name("DiscardPile"),
    duration: 1.0f,
    holdTime: 0.5f
);
```

## DragFromTo

Drag between screen positions in pixels:

```csharp
await DragFromTo(new Vector2(100, 300), new Vector2(400, 300));

// With custom timing
await DragFromTo(
    new Vector2(100, 300),
    new Vector2(400, 300),
    duration: 1.0f,
    holdTime: 0.5f
);

// From a normalized position: convert to pixels first
var start = new Vector2(Screen.width * 0.25f, Screen.height * 0.75f);
await DragFromTo(start, start + new Vector2(0, -200));
```

## Sliders and Scrollbars

```csharp
// Drag a slider handle from 25% to 75%
await DragSlider(Name("VolumeSlider"), 0.25f, 0.75f);

// Slower drag
await DragSlider(Name("ProgressSlider"), 0f, 1f, duration: 1.0f);

// Click the slider track at a value
await SetSlider(Name("VolumeSlider"), 0.5f);

// Click a scrollbar at a value
await SetScrollbar(Name("ListScrollbar"), 1f);
```

All values are normalized (0-1); values outside that range throw.

## Scroll

Mouse-wheel scroll over an element:

```csharp
// Positive delta scrolls up, negative scrolls down
await Scroll(Name("ScrollView"), -120f);
await Scroll(Name("ContentList"), 120f);

// Directional scroll: "up", "down", "left", "right" with a 0-1 amount
await Scroll(Name("ScrollView"), "down", 0.5f);

// At a pixel position
await ScrollAt(new Vector2(Screen.width / 2f, Screen.height / 2f), -120f);
```

## ScrollTo

Drag a `ScrollRect` until a target element is visible inside its viewport. Direction (horizontal, vertical or both) is detected from where the target sits relative to the viewport:

```csharp
// Scroll an inventory list until the item is visible; returns the target GameObject
var item = await ScrollTo(Name("InventoryList"), Name("RareItem"), searchTime: 5f);

// Scroll to an item and click it
await ScrollToAndClick(Name("SettingsList"), Text("Advanced"));
```

`maxScrollAttempts` (default 20) limits how many drags are tried; `throwIfMissing: false` returns `null` / `false` instead of failing.

## Swipe

Quick one-finger swipe (see [[Gesture Input]] for multi-touch):

```csharp
// Swipe on an element
await Swipe(Name("Card"), SwipeDirection.Left);
await Swipe(Name("Page"), SwipeDirection.Up);

// Custom distance (fraction of the screen)
await Swipe(Name("Gallery"), SwipeDirection.Left, distance: 0.5f);

// At screen center
await Swipe(SwipeDirection.Left, distance: 0.3f);

// At a normalized position
await SwipeAt(0.5f, 0.5f, SwipeDirection.Down);
```

## Practical Examples

### Drag and Drop Inventory

```csharp
await DragTo(Name("Sword"), Name("WeaponSlot"));
await DragTo(Name("UselessItem"), Name("TrashCan"));
```

### Scrolling Through Content

```csharp
await Scroll(Name("ItemList"), -200f);
await Wait(0.5f);  // let inertia settle
await Scroll(Name("ItemList"), -200f);
```

### Card Swiping

```csharp
await Swipe(Name("ProfileCard"), SwipeDirection.Right);  // Like
await Swipe(Name("ProfileCard"), SwipeDirection.Left);   // Pass
```

### Slider Adjustment

```csharp
await ClickSlider(Name("Volume"), 0.5f);         // jump to roughly half
await DragSlider(Name("Volume"), 0.5f, 0.75f);   // then drag to 75%
```

### Reordering List Items

```csharp
await Drag(Name("ListItem_3"), new Vector2(0, 100));
```

## Parameters Reference

### Drag
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search` | Search | required | Element to drag |
| `direction` | Vector2 | required | Drag offset in pixels |
| `duration` | float | 0.15 | Seconds spent moving |
| `searchTime` | float | -1 (`DefaultSearchTime`) | Seconds to wait for the element |
| `index` | int | 0 | Which match to drag |
| `holdTime` | float | 0.05 | Seconds held before moving |
| `button` | PointerButton | Left | Mouse button |

### DragTo
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fromSearch` | Search | required | Element to drag |
| `toSearch` | Search | required | Drop destination |
| `duration` | float | 0.15 | Seconds spent moving |
| `searchTime` | float | -1 | Seconds to wait for each element |
| `holdTime` | float | 0.05 | Seconds held before moving |
| `button` | PointerButton | Left | Mouse button |

### DragSlider
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search` | Search | required | Slider element |
| `fromValue` | float | required | Start value (0-1) |
| `toValue` | float | required | End value (0-1) |
| `duration` | float | 0.15 | Seconds spent moving |
| `searchTime` | float | -1 | Seconds to wait for the slider |
| `holdTime` | float | 0.05 | Seconds held before moving |

### Swipe
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search` | Search | required | Element to swipe on |
| `direction` | SwipeDirection | required | Left, Right, Up, Down |
| `distance` | float | 0.2 | Swipe distance as a fraction of the screen |
| `duration` | float | 0.15 | Swipe duration in seconds |
| `throwIfMissing` | bool | true | Fail when the element isn't found |
| `searchTime` | float | 10 | Seconds to wait for the element |

## Related Pages

- [[Test Actions]]
- [[Gesture Input]]
- [[Click Actions]]
