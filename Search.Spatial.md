# Search Spatial Filters

Filter elements based on their screen position and visibility.

## Overview

Spatial filters let you find elements based on where they appear on screen. This is useful for:
- Finding elements in specific UI regions (top bar, bottom nav, etc.)
- Ensuring elements are actually visible before interacting
- Disambiguating elements by their screen location

## Filters

### InRegion (Predefined)

Filter to elements within a predefined screen region using a 3x3 grid.

```csharp
// Find buttons in the top-right corner
await Click(Type<Button>().InRegion(ScreenRegion.TopRight));

// Find elements in the center of the screen
await Click(Name("*Item*").InRegion(ScreenRegion.Center));
```

#### Available Regions

```
┌─────────────┬─────────────┬─────────────┐
│  TopLeft    │  TopCenter  │  TopRight   │
├─────────────┼─────────────┼─────────────┤
│ MiddleLeft  │   Center    │ MiddleRight │
├─────────────┼─────────────┼─────────────┤
│ BottomLeft  │BottomCenter │ BottomRight │
└─────────────┴─────────────┴─────────────┘
```

| Region | Description |
|--------|-------------|
| `ScreenRegion.TopLeft` | Upper-left third |
| `ScreenRegion.TopCenter` | Upper-middle third |
| `ScreenRegion.TopRight` | Upper-right third |
| `ScreenRegion.MiddleLeft` | Middle-left third |
| `ScreenRegion.Center` | Center of screen |
| `ScreenRegion.MiddleRight` | Middle-right third |
| `ScreenRegion.BottomLeft` | Lower-left third |
| `ScreenRegion.BottomCenter` | Lower-middle third |
| `ScreenRegion.BottomRight` | Lower-right third |

### InRegion (Custom Bounds)

Filter to elements within custom normalized bounds (0-1 range).

```csharp
// Left half of screen (x: 0-50%, y: 0-100%)
await Click(Type<Button>().InRegion(0f, 0f, 0.5f, 1f));

// Top quarter of screen
await Click(Name("*").InRegion(0f, 0.75f, 1f, 1f));

// Custom rectangle
await Click(Type<Slider>().InRegion(0.2f, 0.3f, 0.8f, 0.7f));
```

Parameters: `InRegion(xMin, yMin, xMax, yMax)` where:
- `xMin`, `xMax`: Horizontal bounds (0 = left, 1 = right)
- `yMin`, `yMax`: Vertical bounds (0 = bottom, 1 = top)

### RequiresReceiver

Filter to elements where EventSystem raycasts find receivers with specified handler interfaces at the element's screen position. Useful for ensuring clickable/draggable elements are actually reachable.

```csharp
using UnityEngine.EventSystems;

// Find only buttons that have a click handler at their position
await Click(Type<Button>().RequiresReceiver(typeof(IPointerClickHandler)));

// Find draggable elements
var draggables = await FindAll(
    Name("Item*").RequiresReceiver(typeof(IDragHandler), typeof(IBeginDragHandler))
);

// Access found receivers after search
var search = new Search().Name("MyButton").RequiresReceiver(typeof(IPointerClickHandler));
var element = await search.Find();
foreach (var receiver in search.Receivers)
{
    Debug.Log($"Found receiver: {receiver.name}");
}
```

Handler interfaces to check:
| Interface | Use Case |
|-----------|----------|
| `IPointerClickHandler` | Click targets |
| `IPointerUpHandler` | Click/tap release |
| `IPointerDownHandler` | Press/hold |
| `IDragHandler` | Drag operations |
| `IBeginDragHandler` | Drag start |
| `IScrollHandler` | Scroll targets |
| `ISelectHandler` | Selection/focus |

### Visible

Filter to elements that are currently visible in the viewport.

```csharp
// Find only visible buttons
await Click(Type<Button>().Visible().First());

// Get all visible items in a scroll view
var visibleItems = await FindAll<RectTransform>(Name("Item*").Visible());
```

This filters out elements that are:
- Outside the camera's view
- Scrolled out of a ScrollRect's viewport
- Behind other UI elements (based on rect bounds, not raycasting)

## Examples

### Navigation Bars

```csharp
// Click back button (usually top-left)
await Click(Name("*Back*|*Close*").InRegion(ScreenRegion.TopLeft));

// Click next button (usually bottom-right)
await Click(Text("Next|Continue").InRegion(ScreenRegion.BottomRight));

// Click settings in top-right corner
await Click(Sprite("settings_*").InRegion(ScreenRegion.TopRight));
```

### Scroll Views

```csharp
// Click first visible item in a list
await Click(Name("ListItem*").Visible().First());

// Count visible items
var visible = await FindAll<RectTransform>(Name("Item*").Visible());
Debug.Log($"{visible.Count} items currently visible");

// Scroll until item is visible, then click
await ScrollTo("ItemList", Text("Target Item"));
await Click(Text("Target Item").Visible());
```

### Disambiguation

```csharp
// Multiple "Submit" buttons - click the one at the bottom
await Click(Text("Submit").InRegion(ScreenRegion.BottomCenter));

// Multiple close buttons - click the one in top-right
await Click(Name("CloseButton").InRegion(ScreenRegion.TopRight).First());
```

### Combining with Other Filters

```csharp
// Find visible, interactable button in center region
await Click(
    Type<Button>()
        .Visible()
        .Interactable()
        .InRegion(ScreenRegion.Center)
        .First()
);

// Find slider in left half of screen, inside settings panel
await ClickSlider(
    Type<Slider>()
        .HasAncestor("SettingsPanel")
        .InRegion(0f, 0f, 0.5f, 1f),
    0.75f
);
```

## Use Cases

### Testing Different Screen Areas

```csharp
// Verify buttons exist in expected regions
Assert.IsNotNull(await Find<Button>(Name("Menu").InRegion(ScreenRegion.TopLeft)));
Assert.IsNotNull(await Find<Button>(Text("Play").InRegion(ScreenRegion.Center)));
Assert.IsNotNull(await Find<Button>(Name("Settings").InRegion(ScreenRegion.TopRight)));
```

### Responsive UI Testing

```csharp
// Check that navigation stays in bottom area
var navButtons = await FindAll<Button>(
    Type<Button>().HasAncestor("BottomNav").InRegion(0f, 0f, 1f, 0.15f)
);
Assert.Greater(navButtons.Count, 0, "Navigation should be at bottom");
```

## Spatial Positioning Helpers

Compare positions and relationships between UI elements. These methods work on any Search result.

### Screen Position Properties

| Property | Type | Description |
|----------|------|-------------|
| `ScreenCenter` | Vector2 | Screen-space center position of the element |
| `ScreenBounds` | Rect | Screen-space bounding rectangle |

```csharp
// Get screen position of an element
var center = new Search().Name("Button").ScreenCenter;
var bounds = new Search().Name("Panel").ScreenBounds;

// Use in assertions
Assert.Greater(new Search().Name("Header").ScreenCenter.y,
               new Search().Name("Footer").ScreenCenter.y);
```

### World Position Properties

| Property | Type | Description |
|----------|------|-------------|
| `WorldPosition` | Vector3 | World-space transform position |
| `WorldBounds` | Bounds | World-space bounds from Renderer or Collider |

```csharp
// Get world position (useful for 3D objects)
var pos = new Search().Name("Player").WorldPosition;
var bounds = new Search().Name("Enemy").WorldBounds;
```

### Relative Position Methods

Compare positions between two elements:

| Method | Description |
|--------|-------------|
| `IsAbove(other)` | True if this element is above another (screen Y) |
| `IsBelow(other)` | True if this element is below another |
| `IsLeftOf(other)` | True if this element is to the left |
| `IsRightOf(other)` | True if this element is to the right |
| `DistanceTo(other)` | Screen-space distance between centers |
| `WorldDistanceTo(other)` | World-space distance between positions |

```csharp
var header = new Search().Name("Header");
var footer = new Search().Name("Footer");
var leftPanel = new Search().Name("LeftPanel");
var rightPanel = new Search().Name("RightPanel");

// Position assertions
Assert.IsTrue(header.IsAbove(footer));
Assert.IsTrue(leftPanel.IsLeftOf(rightPanel));

// Distance checks
var distance = header.DistanceTo(footer);
Assert.Greater(distance, 100f, "Header and footer should be far apart");
```

### Overlap and Containment

| Method | Description |
|--------|-------------|
| `Overlaps(other)` | True if screen bounds overlap |
| `Contains(other)` | True if this element fully contains another |
| `WorldIntersects(other)` | True if world bounds intersect |
| `WorldContains(other)` | True if world bounds fully contain another |

```csharp
var container = new Search().Name("Container");
var child = new Search().Name("ChildElement");

Assert.IsTrue(container.Contains(child), "Container should contain child");
Assert.IsTrue(container.Overlaps(child), "Container should overlap child");
```

### Alignment Checks

| Method | Description |
|--------|-------------|
| `IsHorizontallyAligned(other, tolerance)` | True if Y centers match (within tolerance) |
| `IsVerticallyAligned(other, tolerance)` | True if X centers match (within tolerance) |

```csharp
var label = new Search().Name("Label");
var input = new Search().Name("InputField");

// Check horizontal alignment (same row)
Assert.IsTrue(label.IsHorizontallyAligned(input, 5f),
              "Label and input should be on same row");

// Check vertical alignment (same column)
var btn1 = new Search().Name("Button1");
var btn2 = new Search().Name("Button2");
Assert.IsTrue(btn1.IsVerticallyAligned(btn2, 10f));
```

### Depth Checks (3D)

| Method | Description |
|--------|-------------|
| `IsInFrontOf(other)` | True if closer to camera |
| `IsBehind(other)` | True if further from camera |

```csharp
var foreground = new Search().Name("ForegroundObject");
var background = new Search().Name("BackgroundObject");

Assert.IsTrue(foreground.IsInFrontOf(background));
Assert.IsTrue(background.IsBehind(foreground));
```

### Common Patterns

#### Verify UI Layout

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class LayoutTest
{
    [Test]
    public async Task VerifyLayoutOrdering()
    {
        var header = new Search().Name("Header");
        var content = new Search().Name("Content");
        var footer = new Search().Name("Footer");

        // Verify vertical ordering
        Assert.IsTrue(header.IsAbove(content));
        Assert.IsTrue(content.IsAbove(footer));

        // Verify content is between header and footer
        Assert.IsTrue(content.ScreenCenter.y < header.ScreenCenter.y);
        Assert.IsTrue(content.ScreenCenter.y > footer.ScreenCenter.y);
    }
}
```

#### Verify Button Row

```csharp
// Verify buttons are in a horizontal row
var cancel = new Search().Name("CancelButton");
var confirm = new Search().Name("ConfirmButton");

Assert.IsTrue(cancel.IsHorizontallyAligned(confirm, 5f),
              "Buttons should be on same row");
Assert.IsTrue(cancel.IsLeftOf(confirm),
              "Cancel should be left of Confirm");
```

## Related Pages

- [[Search Queries]]
- [[Search.Hierarchy]]
- [[Search.Ordering]]
- [[Search Chaining]]
- [[Reflection Access]]
