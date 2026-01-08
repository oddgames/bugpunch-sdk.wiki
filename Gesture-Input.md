# Gesture Input

Multi-touch gesture methods for pinch, rotate, and two-finger interactions.

## Pinch

Two-finger pinch gesture for zoom:

```csharp
// Pinch in (zoom out) - scale < 1
await Pinch("ZoomableImage", 0.5f);

// Pinch out (zoom in) - scale > 1
await Pinch("MapView", 2.0f);

// With custom finger distance
await Pinch("Photo", 1.5f, fingerDistance: 100f);
```

## Rotate

Two-finger rotation gesture:

```csharp
// Rotate 45 degrees clockwise
await Rotate("RotatableObject", 45f);

// Rotate counter-clockwise
await Rotate("Dial", -90f);

// With custom parameters
await Rotate("Compass", 180f, fingerDistance: 80f, duration: 1f);
```

## TwoFingerSwipe

Swipe with two fingers:

```csharp
// Two-finger swipe left
await TwoFingerSwipe("ScrollArea", SwipeDirection.Left);

// Two-finger swipe up
await TwoFingerSwipe("Page", SwipeDirection.Up);

// With custom spacing
await TwoFingerSwipe("Panel", SwipeDirection.Right, fingerSpacing: 50f);
```

## Gesture Parameters

### Common Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fingerDistance` | float | 100 | Starting distance between fingers (pixels) |
| `fingerSpacing` | float | 50 | Spacing between fingers for swipes (pixels) |
| `duration` | float | 0.5 | Gesture duration in seconds |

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

## Gesture Coordinates

Gestures are performed at the center of the target element:
- UI elements: Center of RectTransform bounds in screen space
- 3D objects: World position projected to screen space

## Related Pages

- [[Test Actions]]
- [[Drag Actions]]
- [[Click Actions]]
