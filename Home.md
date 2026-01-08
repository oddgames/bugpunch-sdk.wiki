# UITest Framework

A UI automation testing framework for Unity projects.

## Quick Start

### 1. Install via Unity Package Manager

Add to your `Packages/manifest.json`:
```json
"com.oddgames.uitest": "https://github.com/oddgames/ui-automation.git?path=package#v1.0.23"
```

### 2. Create a Test

```csharp
using Cysharp.Threading.Tasks;
using ODDGames.UITest;

[UITest(Feature = "Login", Story = "User can log in")]
public class LoginTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Wait for login screen
        await Wait(Search.ByName("LoginScreen"), seconds: 10);

        // Fill form using adjacent labels
        await TextInput(Search.ByAdjacent("Username:"), "testuser");
        await TextInput(Search.ByAdjacent("Password:"), "password");

        // Submit and verify
        await Click("Login");
        await Wait(Search.ByName("MainMenu"), seconds: 10);
    }
}
```

### 3. Run the Test

Attach your test script to a GameObject in the scene and enter Play mode.

## Requirements

- Unity 2022.3+
- Input System Package (New Input System only)
- TextMeshPro
- UniTask

## Documentation

### Getting Started
- [[Installation]]
- [[Creating Your First Test]]
- [[Test Attributes]]

### Search API
- [[Search Queries]] - Overview of finding UI elements
- [[Search.ByName]] - Find by GameObject name
- [[Search.ByText]] - Find by text content
- [[Search.ByType]] - Find by component type
- [[Search.ByAdjacent]] - Find by adjacent label text
- [[Search.ByPath]] - Find by hierarchy path
- [[Search Chaining]] - Combine conditions
- [[Availability Filtering]] - Active/Inactive, Enabled/Disabled

### Test Actions
- [[Click Actions]] - Click, DoubleClick, Hold
- [[Text Input]] - TextInput, PressKey, PressKeys
- [[Drag Actions]] - Drag, DragTo, DragSlider
- [[Gesture Input]] - Swipe, Pinch, Rotate, TwoFingerSwipe
- [[Wait and Find]] - Wait, Find, FindAll

### Advanced
- [[Test Recording]] - Record interactions to generate tests
- [[Best Practices]] - Writing maintainable tests
- [[Samples]] - Example tests and scenes

## Links

- [GitHub Repository](https://github.com/oddgames/ui-automation)
- [Changelog](https://github.com/oddgames/ui-automation/blob/main/package/CHANGELOG.md)
