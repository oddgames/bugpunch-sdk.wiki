# Drag Actions

Methods for dragging elements, scrolling, and drag-and-drop operations.

## Drag

Drag an element by a vector offset:

```csharp
// Drag element 200 pixels to the right
await Drag("DraggableItem", new Vector2(200, 0));

// Drag element down
await Drag(Search.ByName("ScrollContent"), new Vector2(0, -100));

// Custom duration
await Drag("Slider", new Vector2(100, 0), duration: 0.5f);
```

### Drag Overloads

```csharp
// On specific element
await Drag(Search search, Vector2 direction, float duration = 0.5f);

// At screen center
await Drag(Vector2 direction, float duration = 0.5f);

// At specific screen position (percentages 0-1)
await DragAt(float xPercent, float yPercent, Vector2 direction, float duration = 0.5f);
```

## DragAt

Drag from a specific screen position:

```csharp
// Drag from center of screen
await DragAt(0.5f, 0.5f, new Vector2(100, 0), duration: 0.5f);

// Drag from top-left quadrant
await DragAt(0.25f, 0.75f, new Vector2(0, -200), duration: 0.3f);
```

## DragTo

Drag one element to another:

```csharp
// Drag item to drop zone
await DragTo("InventoryItem", "EquipmentSlot");

// With search
await DragTo(
    Search.ByName("DraggableCard"),
    Search.ByName("DiscardPile"),
    duration: 0.3f
);
```

## DragFromTo

Drag between screen positions:

```csharp
// Drag from one position to another
await DragFromTo(
    new Vector2(100, 300),
    new Vector2(400, 300),
    duration: 0.5f
);
```

## DragSlider

Drag a slider between positions:

```csharp
// Drag slider from 25% to 75%
await DragSlider("VolumeSlider", 0.25f, 0.75f);

// Drag from current position to max
await DragSlider(Search.ByName("ProgressSlider"), 0f, 1f);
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
| `duration` | float | Drag duration in seconds (default: 0.5) |

### DragTo
| Parameter | Type | Description |
|-----------|------|-------------|
| `source` | Search/string | Element to drag |
| `target` | Search/string | Drop destination |
| `duration` | float | Drag duration in seconds (default: 0.5) |

### Swipe
| Parameter | Type | Description |
|-----------|------|-------------|
| `search` | Search/string | Element to swipe |
| `direction` | SwipeDirection | Left, Right, Up, Down |
| `distance` | float | Swipe distance as screen percentage (default: 0.2) |

## Related Pages

- [[Test Actions]]
- [[Gesture Input]]
- [[Click Actions]]
