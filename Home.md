# UIAutomation Framework

A UI automation testing framework for Unity projects.

## Quick Start

### 1. Install via Unity Package Manager

Add to your `Packages/manifest.json`:
```json
"au.com.oddgames.uiautomation": "https://github.com/oddgames/ui-automation.git?path=package#v1.2.9"
```

### 2. Create a Test

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class LoginTests : UIAutomationTestFixture
{
    [Test]
    public async Task Login_WithValidCredentials_Succeeds()
    {
        await LoadScene("LoginScene");

        // Fill form using adjacent labels
        await TextInput(Adjacent("Username:"), "testuser");
        await TextInput(Adjacent("Password:"), "password");

        // Submit and verify
        await Click(Text("Login"));
        await WaitFor(Name("MainMenu"), seconds: 10);
    }
}
```

### 3. Run the Test

Open **Window > General > Test Runner** and run your PlayMode tests.

## Requirements

- Unity 2022.3+
- Input System Package (New Input System only)
- TextMeshPro

## Documentation

### Getting Started
- [[Installation]]
- [[Creating Your First Test]]
- [[UIAutomationTestFixture]] - Base class with input isolation, scene loading, and more

### Search API

**Basic Filters**
- [[Search Queries]] - Overview of finding UI elements
- [[Search.Name]] - Find by GameObject name
- [[Search.Text]] - Find by text content
- [[Search.Type]] - Find by component type
- [[Search.Texture]] - Find by texture/sprite name
- [[Search.Path]] - Find by hierarchy path
- [[Search.Tag]] - Find by Unity tag
- [[Search.Any]] - Find by name, text, sprite, or path

**Proximity Filters**
- [[Search.Adjacent]] - Find by adjacent label text
- [[Search.Near]] - Find nearest element to text

**Hierarchy Filters**
- [[Search.Hierarchy]] - HasParent, HasAncestor, HasChild, HasDescendant, HasSibling, GetParent, GetChild

**Spatial Filters**
- [[Search.Spatial]] - InRegion, Visible

**Ordering & Selection**
- [[Search.Ordering]] - First, Last, Skip, Take, OrderBy, Randomize

**Modifiers**
- [[Search.Modifiers]] - Not, With, Where, Or, Interactable
- [[Availability Filtering]] - IncludeInactive, IncludeDisabled

**Combining**
- [[Search Chaining]] - Combine multiple conditions

**Reflection**
- [[Reflection Access]] - Search.Reflect(), Property(), game state access
- [[Indexers]] - Array, list, and dictionary access

### Test Actions
- [[Click Actions]] - Click, DoubleClick, Hold
- [[Text Input]] - TextInput, PressKey, PressKeys
- [[Drag Actions]] - Drag, DragTo, DragSlider
- [[Gesture Input]] - Swipe, Pinch, Rotate, TwoFingerSwipe
- [[Wait and Find]] - Wait, WaitFor, Find, FindAll
- [[Assertions]] - NUnit assertions with Find and GetValue
- [[GameObject Manipulation]] - Disable, Enable, Freeze, Teleport, NoClip, Clip

### Diagnostics
- [[Test Report]] - Automatic screenshots, video recording, hierarchy snapshots, and console capture
- [[Server Integration]] - Auto-upload test sessions to a centralized server

### Advanced
- [[Best Practices]] - Writing maintainable tests
- [[Samples]] - Example tests and scenes

## Links

- [GitHub Repository](https://github.com/oddgames/ui-automation)
- [Changelog](https://github.com/oddgames/ui-automation/blob/main/package/CHANGELOG.md)
