# Gesture Input

Touch gesture methods: swipe, pinch, rotate and two-finger swipe. Every gesture can target an element via `Search`, the screen centre, or an explicit position.

```csharp
using static ODDGames.BugpunchSdk.ActionExecutor;
```

## Swipe

Single-finger swipe (a quick drag with no hold):

```csharp
// Swipe on an element
await Swipe(Name("Card"), SwipeDirection.Left);
await Swipe(Name("Page"), SwipeDirection.Up);

// At screen center
await Swipe(SwipeDirection.Right, distance: 0.3f);

// At a normalized position
await SwipeAt(0.5f, 0.5f, SwipeDirection.Down, distance: 0.2f);
```

### Swipe Overloads

```csharp
// On an element
await Swipe(Search search, SwipeDirection direction, float distance = 0.2f, float duration = 0.15f, bool throwIfMissing = true, float searchTime = 10);

// At screen center
await Swipe(SwipeDirection direction, float distance = 0.2f, float duration = 0.15f);

// At a normalized screen position (0-1)
await SwipeAt(float xPercent, float yPercent, SwipeDirection direction, float distance = 0.2f, float duration = 0.15f);

// At a pixel position, direction as "up" / "down" / "left" / "right"
await SwipeAt(Vector2 position, string direction, float normalizedDistance = 0.2f, float duration = 0.15f);
```

## Pinch

Two-finger pinch. `scale` < 1 pinches in (zoom out), > 1 pinches out (zoom in):

```csharp
// On an element
await Pinch(Name("Map"), 2.0f);

// At screen center
await Pinch(0.5f);

// At a normalized position
await PinchAt(0.5f, 0.5f, 1.5f);
```

### Pinch Overloads

```csharp
// On an element
await Pinch(Search search, float scale, float duration = 0.15f, bool throwIfMissing = true, float searchTime = 10);

// At screen center
await Pinch(float scale, float duration = 0.15f);

// At a normalized screen position (0-1)
await PinchAt(float xPercent, float yPercent, float scale, float duration = 0.15f);

// At a pixel position
await PinchAt(Vector2 position, float scale, float duration = 0.15f);

// At a pixel position with a custom starting finger distance (pixels from centre)
await PinchAt(Vector2 position, float scale, float duration, float fingerDistancePixels);
```

## Rotate

Two-finger rotation. Positive degrees rotate clockwise, negative counter-clockwise:

```csharp
// On an element
await Rotate(Name("Dial"), 90f);

// At screen center
await Rotate(45f);
await Rotate(-90f);

// At a normalized position
await RotateAt(0.5f, 0.5f, 180f);

// With custom parameters
await RotateAt(0.5f, 0.5f, 90f, duration: 1f, fingerDistance: 0.1f);
```

### Rotate Overloads

```csharp
// On an element
await Rotate(Search search, float degrees, float duration = 0.15f, float fingerDistance = 0.05f, bool throwIfMissing = true, float searchTime = 10);

// At screen center
await Rotate(float degrees, float duration = 0.15f, float fingerDistance = 0.05f);

// At a normalized screen position (0-1)
await RotateAt(float xPercent, float yPercent, float degrees, float duration = 0.15f, float fingerDistance = 0.05f);

// At a pixel position
await RotateAt(Vector2 position, float degrees, float duration = 0.15f, float fingerDistance = 0.05f);

// At a pixel position with a pixel radius
await RotateAtPixels(Vector2 position, float degrees, float duration, float radiusPixels);
```

## TwoFingerSwipe

Swipe with two fingers side by side:

```csharp
// On an element (direction as a string)
await TwoFingerSwipe(Name("MapView"), "up");

// At screen center
await TwoFingerSwipe(SwipeDirection.Up);
await TwoFingerSwipe(SwipeDirection.Left);

// At a normalized position
await TwoFingerSwipeAt(0.5f, 0.5f, SwipeDirection.Right);
```

### TwoFingerSwipe Overloads

```csharp
// On an element, direction "up" / "down" / "left" / "right"
await TwoFingerSwipe(Search search, string direction, float distance = 0.2f, float duration = 0.15f, float fingerSpacing = 0.03f, bool throwIfMissing = true, float searchTime = 10);

// At screen center
await TwoFingerSwipe(SwipeDirection direction, float normalizedDistance = 0.2f, float duration = 0.15f, float fingerSpacing = 0.03f);

// At a normalized screen position (0-1)
await TwoFingerSwipeAt(float xPercent, float yPercent, SwipeDirection direction, float normalizedDistance = 0.2f, float duration = 0.15f, float fingerSpacing = 0.03f);

// At a pixel position
await TwoFingerSwipeAt(Vector2 position, string direction, float normalizedDistance = 0.2f, float duration = 0.15f, float fingerSpacing = 0.03f);
```

## Coordinates

- **Search overloads** gesture at the centre of the element's screen bounds.
- **No-position overloads** use the screen centre.
- **`float xPercent, float yPercent`** overloads take fractions of the screen: x 0 = left, 1 = right; y 0 = bottom, 1 = top.
- **`Vector2 position`** overloads take pixel coordinates.

## Gesture Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `duration` | 0.15 | Gesture duration in seconds |
| `distance` / `normalizedDistance` | 0.2 | Swipe length as a fraction of screen height |
| `fingerDistance` | 0.05 | Rotate: finger distance from centre as a fraction of the shorter screen side |
| `fingerSpacing` | 0.03 | Two-finger swipe: finger spacing as a fraction of screen height |
| `scale` | required | Pinch: < 1 = pinch in, > 1 = pinch out |
| `degrees` | required | Rotate: positive = clockwise |

Normalized values outside 0-1 throw.

## Practical Examples

### Map/Photo Viewer

```csharp
// Zoom in on the map
await Pinch(Name("Map"), 2.0f);

// Pan around
await Swipe(Name("Map"), SwipeDirection.Left, distance: 0.3f);

// Zoom back out
await Pinch(Name("Map"), 0.5f);
```

### 3D Object Manipulation

```csharp
// Rotate to view different angles
await Rotate(45f);
await Wait(0.5f);
await Rotate(45f);

// Scale up for detail
await Pinch(1.5f);
```

### Two-Finger Navigation

```csharp
// Two-finger swipe to go back
await TwoFingerSwipe(SwipeDirection.Right);
```

## Related Pages

- [[Test Actions]]
- [[Drag Actions]]
- [[Click Actions]]
