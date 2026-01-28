# Gesture Input

Multi-touch gesture methods for pinch, rotate, and two-finger interactions.

## Swipe

Single-finger swipe gesture - the only gesture that supports targeting a specific element:

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Swipe on element
await Swipe(Name("Card"), SwipeDirection.Left);
await Swipe(Name("Page"), SwipeDirection.Up);

// At screen center
await Swipe(SwipeDirection.Right, distance: 0.3f);

// At specific position
await SwipeAt(0.5f, 0.5f, SwipeDirection.Down, distance: 0.2f);
```

### Swipe Overloads

```csharp
// On specific element (Search-based)
await Swipe(Search search, SwipeDirection direction, float distance = 0.2f, float duration = 1.0f);

// At screen center
await Swipe(SwipeDirection direction, float distance = 0.2f, float duration = 1.0f);

// At specific screen position (percentages 0-1)
await SwipeAt(float xPercent, float yPercent, SwipeDirection direction, float distance = 0.2f, float duration = 1.0f);
```

## Pinch

Two-finger pinch gesture for zoom. Pinch gestures operate at screen positions (no element targeting):

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Pinch in (zoom out) at screen center - scale < 1
await Pinch(0.5f);

// Pinch out (zoom in) at screen center - scale > 1
await Pinch(2.0f);

// Pinch at specific screen position
await PinchAt(0.5f, 0.5f, 1.5f);
```

### Pinch Overloads

```csharp
// At screen center
await Pinch(float scale, float duration = 1.0f);

// At specific screen position (percentages 0-1)
await PinchAt(float xPercent, float yPercent, float scale, float duration = 1.0f);

// At specific pixel position
await PinchAt(Vector2 position, float scale, float duration = 1.0f);

// At specific pixel position with custom finger distance
await PinchAt(Vector2 position, float scale, float duration, float fingerDistancePixels);
```

## Rotate

Two-finger rotation gesture. Rotate gestures operate at screen positions (no element targeting):

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Rotate 45 degrees clockwise at screen center
await Rotate(45f);

// Rotate counter-clockwise at screen center
await Rotate(-90f);

// Rotate at specific screen position
await RotateAt(0.5f, 0.5f, 180f);

// With custom parameters
await RotateAt(0.5f, 0.5f, 90f, duration: 1f, fingerDistance: 0.1f);
```

### Rotate Overloads

```csharp
// At screen center
await Rotate(float degrees, float duration = 1.0f, float fingerDistance = 0.05f);

// At specific screen position (percentages 0-1)
await RotateAt(float xPercent, float yPercent, float degrees, float duration = 1.0f, float fingerDistance = 0.05f);

// At specific pixel position
await RotateAt(Vector2 position, float degrees, float duration = 1.0f, float fingerDistance = 0.05f);

// At specific pixel position with pixel-based radius
await RotateAtPixels(Vector2 position, float degrees, float duration, float radiusPixels);
```

## TwoFingerSwipe

Swipe with two fingers. Two-finger swipe gestures operate at screen positions (no element targeting):

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Two-finger swipe at screen center
await TwoFingerSwipe(SwipeDirection.Up);
await TwoFingerSwipe(SwipeDirection.Left);

// At specific position
await TwoFingerSwipeAt(0.5f, 0.5f, SwipeDirection.Right);
```

### TwoFingerSwipe Overloads

```csharp
// At screen center
await TwoFingerSwipe(SwipeDirection direction, float normalizedDistance = 0.2f, float duration = 1.0f, float fingerSpacing = 0.03f);

// At specific screen position (percentages 0-1)
await TwoFingerSwipeAt(float xPercent, float yPercent, SwipeDirection direction, float normalizedDistance = 0.2f, float duration = 1.0f, float fingerSpacing = 0.03f);

// At specific pixel position
await TwoFingerSwipeAt(Vector2 position, string direction, float normalizedDistance = 0.2f, float duration = 1.0f, float fingerSpacing = 0.03f);
```

## Position-Based Gestures (*At methods)

For gestures at arbitrary screen positions:

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Pinch at top-right quadrant
await PinchAt(0.75f, 0.75f, 2.0f);

// Rotate at bottom-left
await RotateAt(0.25f, 0.25f, 90f);

// Swipe from center of screen
await SwipeAt(0.5f, 0.5f, SwipeDirection.Left);

// Two-finger swipe at custom position
await TwoFingerSwipeAt(0.5f, 0.3f, SwipeDirection.Up);
```

Position parameters use percentages (0-1):
- `xPercent`: 0 = left edge, 1 = right edge
- `yPercent`: 0 = bottom edge, 1 = top edge

## Gesture Parameters

### Common Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fingerDistance` | float | 0.05 | Distance of fingers from center as % of screen height |
| `fingerSpacing` | float | 0.03 | Spacing between fingers for swipes as % of screen height |
| `duration` | float | 1.0 | Gesture duration in seconds |
| `distance` | float | 0.2 | Swipe distance as % of screen |

### Pinch Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `scale` | float | Scale factor: < 1 = pinch in, > 1 = pinch out |

### Rotate Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `degrees` | float | Rotation angle: positive = clockwise |

## Practical Examples

### Map/Photo Viewer

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Zoom in at center
await Pinch(2.0f);

// Pan around (Swipe supports element targeting)
await Swipe(Name("Map"), SwipeDirection.Left, distance: 0.3f);

// Zoom back out
await Pinch(0.5f);
```

### Image Editor

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Select an image
await Click(Name("Photo_1"));

// Rotate at screen center
await Rotate(90f);

// Scale up at screen center
await Pinch(1.2f);
```

### 3D Object Manipulation

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Rotate at center to view different angles
await Rotate(45f);
await Wait(0.5f);
await Rotate(45f);

// Scale up for detail
await Pinch(1.5f);
```

### Two-Finger Navigation

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Two-finger swipe to go back (iOS-style)
await TwoFingerSwipe(SwipeDirection.Right);
```

### Gestures at Specific Positions

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

// Full-screen pinch zoom at center
await PinchAt(0.5f, 0.5f, 2.0f);

// Rotate at arbitrary position
await RotateAt(0.5f, 0.5f, 45f);
```

## Element Targeting vs Position-Based

**Swipe** is the only gesture that supports targeting specific UI elements via Search:
```csharp
// Swipe supports element targeting
await Swipe(Name("Card"), SwipeDirection.Left);
await Swipe(Text("Dismiss"), SwipeDirection.Right);
```

**Pinch, Rotate, and TwoFingerSwipe** operate at screen positions only:
```csharp
// These use screen center or explicit positions
await Pinch(2.0f);                           // Screen center
await PinchAt(0.5f, 0.5f, 2.0f);             // Position-based
await Rotate(45f);                            // Screen center
await RotateAt(0.5f, 0.5f, 45f);             // Position-based
await TwoFingerSwipe(SwipeDirection.Up);      // Screen center
await TwoFingerSwipeAt(0.5f, 0.5f, SwipeDirection.Up);  // Position-based
```

## Gesture Coordinates

- Swipe on elements: Center of RectTransform bounds in screen space
- *At methods: Screen position from percentages (0-1)
- Screen center methods: Center of the screen (Screen.width/2, Screen.height/2)

## Related Pages

- [[Test Actions]]
- [[Drag Actions]]
- [[Click Actions]]
