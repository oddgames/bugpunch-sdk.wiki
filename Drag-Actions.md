# Drag Actions

Methods for dragging elements, scrolling, and drag-and-drop operations.

## Setup

```csharp
using static ODDGames.UIAutomation.ActionExecutor;
```

## Hold Before Drag

By default, drag operations hold at the start position for 0.5 seconds before moving. This simulates realistic drag behavior and works with UI elements that require a hold-to-initiate-drag. You can customize this with the `holdTime` parameter:

```csharp
// Default behavior: 0.5s hold, then 1s drag
await Drag("DraggableItem", new Vector2(200, 0));

// Skip hold for immediate drag
await Drag("Slider", new Vector2(100, 0), holdTime: 0f);

// Longer hold for elements requiring it
await Drag("LongPressItem", new Vector2(100, 0), holdTime: 1.0f);
```

## Drag

Drag an element by a vector offset:

```csharp
// Drag element 200 pixels to the right
await Drag("DraggableItem", new Vector2(200, 0));

// Drag element down
await Drag(Name("ScrollContent"), new Vector2(0, -100));

// Custom duration and hold time
await Drag("Slider", new Vector2(100, 0), duration: 1.0f, holdTime: 0.5f);
```

### Drag Overloads

```csharp
// On specific element
await Drag(Search search, Vector2 direction, float duration = 1.0f, float holdTime = 0.5f);

// At screen center
await Drag(Vector2 direction, float duration = 1.0f);

// At specific screen position (percentages 0-1)
await DragAt(float xPercent, float yPercent, Vector2 direction, float duration = 1.0f);
```

## DragAt

Drag from a specific screen position:

```csharp
// Drag from center of screen
await DragAt(0.5f, 0.5f, new Vector2(100, 0), duration: 1.0f);

// Drag from top-left quadrant
await DragAt(0.25f, 0.75f, new Vector2(0, -200), duration: 1.0f);
```

## DragTo

Drag one element to another:

```csharp
// Drag item to drop zone
await DragTo("InventoryItem", "EquipmentSlot");

// With search and custom timing
await DragTo(
    Name("DraggableCard"),
    Name("DiscardPile"),
    duration: 1.0f,
    holdTime: 0.5f
);

// Skip hold for faster drag
await DragTo("QuickItem", "Target", holdTime: 0f);
```

## DragFromTo

Drag between screen positions:

```csharp
// Drag from one position to another
await DragFromTo(
    new Vector2(100, 300),
    new Vector2(400, 300),
    duration: 1.0f
);

// With custom hold time
await DragFromTo(
    new Vector2(100, 300),
    new Vector2(400, 300),
    duration: 1.0f,
    holdTime: 0.5f
);
```

## DragSlider

Drag a slider between positions:

```csharp
// Drag slider from 25% to 75%
await DragSlider("VolumeSlider", 0.25f, 0.75f);

// Drag from current position to max
await DragSlider(Name("ProgressSlider"), 0f, 1f);

// With custom timing
await DragSlider("Slider", 0f, 1f, duration: 1.0f, holdTime: 0f);
```

## Scroll

Scroll wheel input on an element:

```csharp
// Scroll down (on element)
await Scroll("ScrollView", delta: -120);

// Scroll up
await Scroll("ContentList", delta: 120);

// At screen center
await Scroll(delta: -120);

// At screen position
await ScrollAt(0.5f, 0.5f, delta: -120);
```

## Swipe

Quick swipe gesture:

```csharp
// Swipe directions
await Swipe("Card", SwipeDirection.Left);
await Swipe("Card", SwipeDirection.Right);
await Swipe("Page", SwipeDirection.Up);
await Swipe("Page", SwipeDirection.Down);

// With custom distance (percentage of screen)
await Swipe("Gallery", SwipeDirection.Left, distance: 0.5f);

// At screen center
await Swipe(SwipeDirection.Left, distance: 0.3f);

// At specific position
await SwipeAt(0.5f, 0.5f, SwipeDirection.Down);
```

## Practical Examples

### Drag and Drop Inventory

```csharp
// Drag item from inventory to equipment slot
await DragTo("Sword", "WeaponSlot");

// Drag item to trash
await DragTo("UselessItem", "TrashCan");
```

### Scrolling Through Content

```csharp
// Scroll down through a list
await Scroll("ItemList", delta: -200);
await Wait(0.5f);  // Wait for scroll to settle
await Scroll("ItemList", delta: -200);
```

### Card Swiping

```csharp
// Swipe through cards
await Swipe("ProfileCard", SwipeDirection.Right);  // Like
await Swipe("ProfileCard", SwipeDirection.Left);   // Pass
```

### Slider Adjustment

```csharp
// Fine-tune a slider
await ClickSlider("Volume", 0.5f);  // Click to approximate position
await DragSlider("Volume", 0.5f, 0.75f);  // Fine-tune with drag
```

### Reordering List Items

```csharp
// Drag item up in the list
await Drag("ListItem_3", new Vector2(0, -100));
```

### Position-Based Dragging

```csharp
// Drag from center without targeting element
await DragAt(0.5f, 0.5f, new Vector2(200, 0));

// Drag between arbitrary positions
await DragFromTo(new Vector2(100, 400), new Vector2(500, 400));
```

## Parameters Reference

### Drag
| Parameter | Type | Description |
|-----------|------|-------------|
| `search` | Search/string | Element to drag |
| `delta` | Vector2 | Drag offset in pixels |
| `duration` | float | Drag duration in seconds (default: 1.0) |
| `holdTime` | float | Time to hold at start before dragging (default: 0.5) |

### DragTo
| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | Search/string | Element to drag |
| `target` | Search/string | Drop destination |
| `duration` | float | Drag duration in seconds (default: 1.0) |
| `holdTime` | float | Time to hold at start before dragging (default: 0.5) |

### DragFromTo
| Parameter | Type | Description |
|-----------|------|-------------|
| `startPos` | Vector2 | Start screen position |
| `endPos` | Vector2 | End screen position |
| `duration` | float | Drag duration in seconds (default: 1.0) |
| `holdTime` | float | Time to hold at start before dragging (default: 0.5) |

### DragSlider
| Parameter | Type | Description |
|-----------|------|-------------|
| `search` | Search/string | Slider element |
| `fromValue` | float | Starting value (0-1) |
| `toValue` | float | Target value (0-1) |
| `duration` | float | Drag duration in seconds (default: 1.0) |
| `holdTime` | float | Time to hold at start before dragging (default: 0.5) |

### Swipe
| Parameter | Type | Description |
|-----------|------|-------------|
| `search` | Search/string | Element to swipe |
| `direction` | SwipeDirection | Left, Right, Up, Down |
| `distance` | float | Swipe distance as screen percentage (default: 0.2) |
| `duration` | float | Swipe duration in seconds (default: 1.0) |

## Related Pages

- [[Test Actions]]
- [[Gesture Input]]
- [[Click Actions]]
