# Test Actions

Overview of all available test actions in UITest.

## Action Categories

### Click Actions
| Method | Description |
|--------|-------------|
| `Click(search)` | Single click on element |
| `DoubleClick(search)` | Double-click on element |
| `Hold(search, duration)` | Press and hold |
| `ClickAny(searches...)` | Click first match from multiple searches |
| `ClickDropdown(search, index/label)` | Select dropdown option |
| `ClickSlider(search, percent)` | Click slider at position |

[[Click Actions]] - Full documentation

### Text Input
| Method | Description |
|--------|-------------|
| `TextInput(search, text, submit)` | Type text into input field |
| `PressKey(keyCode)` | Press single key |
| `PressKeys(keyCodes...)` | Press key combination |

[[Text Input]] - Full documentation

### Drag Actions
| Method | Description |
|--------|-------------|
| `Drag(search, delta, duration)` | Drag by offset |
| `DragTo(source, target, duration)` | Drag to element |
| `DragFromTo(from, to, duration)` | Drag between positions |
| `DragSlider(search, from, to)` | Drag slider |
| `Scroll(search, delta)` | Scroll wheel input |
| `Swipe(search, direction)` | Swipe gesture |

[[Drag Actions]] - Full documentation

### Gesture Input
| Method | Description |
|--------|-------------|
| `Pinch(search, scale)` | Two-finger pinch |
| `Rotate(search, degrees)` | Two-finger rotation |
| `TwoFingerSwipe(search, direction)` | Two-finger swipe |

[[Gesture Input]] - Full documentation

### Wait and Find
| Method | Description |
|--------|-------------|
| `Find<T>(search)` | Find single element |
| `FindAll<T>(search)` | Find all matching elements |
| `Wait(search, seconds)` | Wait for element |
| `Wait(seconds)` | Wait fixed time |

[[Wait and Find]] - Full documentation

### Assertions
| Method | Description |
|--------|-------------|
| `AssertExists(search)` | Assert element exists |
| `AssertNotExists(search)` | Assert element doesn't exist |
| `AssertText(search, text)` | Assert element text matches |
| `AssertToggle(search, on)` | Assert toggle state |
| `AssertSlider(search, value)` | Assert slider value |
| `AssertInteractable(search, interactable)` | Assert interactable state |
| `Assert(path)` | Assert static path is truthy |
| `Assert<T>(path, expected)` | Assert static path equals value |
| `AssertGreater(path, value)` | Assert numeric path > value |
| `AssertLess(path, value)` | Assert numeric path < value |
| `WaitFor(search)` | Wait for element to exist |
| `WaitFor(search, text)` | Wait for text match |
| `WaitFor(search, on)` | Wait for toggle state |
| `WaitForNot(search)` | Wait for element to disappear |
| `WaitFor(path)` | Wait for static path to be truthy |
| `WaitFor<T>(path, expected)` | Wait for static path value |

[[Assertions]] - Full documentation

## Basic Test Structure

```csharp
[UITest(Feature = "Login")]
public class LoginTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Navigate
        await Click("Login");

        // Input
        await TextInput(Search.ByAdjacent("Username:"), "testuser");
        await TextInput(Search.ByAdjacent("Password:"), "password");

        // Submit
        await Click("Submit");

        // Verify
        await Wait(Search.ByName("Dashboard"), seconds: 10);
    }
}
```

## Input Injection

All actions use Unity Input System injection for realistic interaction:

- Mouse clicks are real pointer events
- Keyboard input triggers actual key events
- Touch gestures simulate real touch input

This ensures tests exercise the same code paths as real user interaction.

## Async/Await Pattern

All actions are async and should be awaited:

```csharp
// Correct
await Click("Button");
await TextInput(Search.ByName("Input"), "text");

// Wrong - don't forget await
Click("Button");  // Fire and forget - may cause race conditions
```

## Error Handling

Actions throw exceptions on failure:

```csharp
try
{
    await Click("NonExistentButton");
}
catch (TimeoutException ex)
{
    Debug.LogError($"Could not find button: {ex.Message}");
}
```

Use `required: false` for optional elements:

```csharp
var element = await Find<Button>(Search.ByText("Optional"), required: false);
if (element != null)
{
    await Click("Optional");
}
```

## Related Pages

- [[Click Actions]]
- [[Text Input]]
- [[Drag Actions]]
- [[Gesture Input]]
- [[Wait and Find]]
- [[Assertions]]
- [[Search Queries]]
