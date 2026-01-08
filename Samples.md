# Samples

Example tests demonstrating UITest capabilities.

## Sample Scene

Generate the comprehensive sample scene:

**Window > Analysis > UI Automation > Generate Sample Scene**

This creates a scene with various UI elements for testing.

## Available Sample Tests

The package includes sample tests in `Samples/`:

### ComprehensiveSampleTest

Demonstrates a full test flow through multiple panels:

```csharp
[UITest(Feature = "Samples", Story = "Comprehensive demo")]
public class ComprehensiveSampleTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Navigate to Settings
        await Click("Settings");
        await Wait(Search.ByName("SettingsPanel"));
        await Click("Back");

        // Navigate to Forms
        await Click("Forms");
        await TextInput(Search.ByAdjacent("Username:"), "testuser");
        await TextInput(Search.ByAdjacent("Email:"), "test@example.com");
        await Click("Submit");
        await Wait(Search.ByName("SuccessMessage"));
        await Click("Back");
    }
}
```

### SearchMethodTests

Demonstrates various search methods:

```csharp
// By text
await Click("Settings");

// By name
await Wait(Search.ByName("SettingsPanel"));

// By adjacent label
await TextInput(Search.ByAdjacent("Username:"), "value");

// By type with condition
var slider = await Find<Slider>(
    Search.ByType<Slider>()
        .With<Slider>(s => s.value < 0.5f)
);
```

## Sample UI Panels

### Main Menu
- Navigation buttons to other panels
- Tests basic click navigation

### Settings Panel
- Sliders for volume controls
- Toggles for options
- Tests slider and toggle interactions

### Form Panel
- Text input fields with labels
- Dropdown selection
- Submit button with success message
- Tests form input and ByAdjacent

### Drag Panel
- Draggable items
- Drop zones
- Scroll views
- Tests drag-and-drop operations

### Keyboard Panel
- Text display
- Key press feedback
- Tests keyboard input

### Advanced Panel
- Gesture targets (3D objects)
- Multi-touch interactions
- Tests pinch, rotate, swipe

## Running Samples

1. Generate the sample scene
2. Attach a sample test to a GameObject
3. Enter Play mode
4. Watch the test execute

## Creating Your Own Samples

Use the samples as templates:

```csharp
[UITest(Feature = "MyApp", Story = "My first test")]
public class MyTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Copy and modify sample patterns
        await Click("MyButton");
        await TextInput(Search.ByAdjacent("MyField:"), "value");
        await Wait(Search.ByName("MyResult"));
    }
}
```

## Sample Components

### PanelSwitcher

Handles navigation between sample panels:
- Wires up button click handlers
- Shows/hides panels
- Manages 3D object visibility

### DraggableUI / DropZoneUI

Demonstrates drag-and-drop:
- `DraggableUI` - Makes element draggable
- `DropZoneUI` - Accepts dropped elements

### ClickFeedback

Visual feedback for clicks:
- Briefly changes color on click
- Useful for debugging tests

## Related Pages

- [[Creating Your First Test]]
- [[Test Actions]]
- [[Search Queries]]
