# Gesture Input

Multi-touch gesture methods for pinch, rotate, and two-finger interactions.

## Pinch

Two-finger pinch gesture for zoom:

```csharp
// Pinch in (zoom out) - scale < 1
await Pinch("ZoomableImage", 0.5f);

// Pinch out (zoom in) - scale > 1
await Pinch("MapView", 2.0f);

// With custom finger distance (percentage of screen height)
await Pinch("Photo", 1.5f, fingerDistance: 0.1f);
```

### Pinch Overloads

```csharp
// On specific element
await Pinch(Search search, float scale, float duration = 0.5f, float fingerDistance = 0.05f);

// At screen center
await Pinch(float scale, float duration = 0.5f, float fingerDistance = 0.05f);

// At specific screen position (percentages 0-1)
await PinchAt(float xPercent, float yPercent, float scale, float duration = 0.5f, float fingerDistance = 0.05f);
```

## Rotate

Two-finger rotation gesture:

```csharp
// Rotate 45 degrees clockwise
await Rotate("RotatableObject", 45f);

// Rotate counter-clockwise
await Rotate("Dial", -90f);

// With custom parameters
await Rotate("Compass", 180f, fingerDistance: 0.1f, duration: 1f);
```

### Rotate Overloads

```csharp
// On specific element
await Rotate(Search search, float degrees, float duration = 0.5f, float fingerDistance = 0.05f);

// At screen center
await Rotate(float degrees, float duration = 0.5f, float fingerDistance = 0.05f);

// At specific screen position (percentages 0-1)
await RotateAt(float xPercent, float yPercent, float degrees, float duration = 0.5f, float fingerDistance = 0.05f);
```

## Swipe

Single-finger swipe gesture:

```csharp
// Swipe on element
await Swipe("Card", SwipeDirection.Left);
await Swipe("Page", SwipeDirection.Up);

// At screen center
await Swipe(SwipeDirection.Right, distance: 0.3f);

// At specific position
await SwipeAt(0.5f, 0.5f, SwipeDirection.Down, distance: 0.2f);
```

### Swipe Overloads

```csharp
// On specific element
await Swipe(Search search, SwipeDirection direction, float distance = 0.2f, float duration = 0.3f);

// At screen center
await Swipe(SwipeDirection direction, float distance = 0.2f, float duration = 0.3f);

// At specific screen position
await SwipeAt(float xPercent, float yPercent, SwipeDirection direction, float distance = 0.2f, float duration = 0.3f);
```

## TwoFingerSwipe

Swipe with two fingers:

```csharp
// Two-finger swipe on element
await TwoFingerSwipe("ScrollArea", SwipeDirection.Left);

// At screen center
await TwoFingerSwipe(SwipeDirection.Up);

// At specific position
await TwoFingerSwipeAt(0.5f, 0.5f, SwipeDirection.Right);
```

### TwoFingerSwipe Overloads

```csharp
// On specific element
await TwoFingerSwipe(Search search, SwipeDirection direction, float distance = 0.2f, float duration = 0.3f, float fingerSpacing = 0.03f);

// At screen center
await TwoFingerSwipe(SwipeDirection direction, float distance = 0.2f, float duration = 0.3f, float fingerSpacing = 0.03f);

// At specific screen position
await TwoFingerSwipeAt(float xPercent, float yPercent, SwipeDirection direction, float distance = 0.2f, float duration = 0.3f, float fingerSpacing = 0.03f);
```

## Position-Based Gestures (*At methods)

For gestures at arbitrary screen positions without targeting an element:

```csharp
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
| `duration` | float | 0.5 | Gesture duration in seconds |
| `distance` | float | 0.2 | Swipe distance as % of screen |

### Pinch Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `scale` | float | Scale factor: < 1 = pinch in, > 1 = pinch out |

### Rotate Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `degrees` | float | Rotation angle: positive = clockwise |

## Works with UI and 3D Objects

Gesture methods work with both UI elements and 3D objects:

```csharp
// UI element
await Pinch("ZoomablePanel", 1.5f);

// 3D object (uses Transform center)
await Rotate("3DModel", 90f);
await Pinch("ScalableObject", 2.0f);
```

## Practical Examples

### Map/Photo Viewer

```csharp
// Zoom in on a location
await Pinch("Map", 2.0f);

// Pan around
await Drag("Map", new Vector2(-100, -50));

// Zoom back out
await Pinch("Map", 0.5f);
```

### Image Editor

```csharp
// Select an image
await Click("Photo_1");

// Rotate it
await Rotate("SelectedPhoto", 90f);

// Scale it up
await Pinch("SelectedPhoto", 1.2f);
```

### 3D Object Manipulation

```csharp
// Rotate 3D model to view different angles
await Rotate("ProductModel", 45f);
await Wait(0.5f);
await Rotate("ProductModel", 45f);

// Scale up for detail
await Pinch("ProductModel", 1.5f);
```

### Two-Finger Navigation

```csharp
// Two-finger swipe to go back (iOS-style)
await TwoFingerSwipe("MainView", SwipeDirection.Right);
```

### Gestures Without Target Element

```csharp
// Full-screen pinch zoom (no specific element)
await PinchAt(0.5f, 0.5f, 2.0f);

// Rotate at arbitrary position
await RotateAt(0.5f, 0.5f, 45f);
```

## Gesture Coordinates

Gestures are performed at the center of the target element:
- UI elements: Center of RectTransform bounds in screen space
- 3D objects: World position projected to screen space
- *At methods: Screen position from percentages

## Related Pages

- [[Test Actions]]
- [[Drag Actions]]
- [[Click Actions]]
