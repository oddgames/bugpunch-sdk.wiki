# Test Actions

Overview of all available test actions in UIAutomation.

## Action Categories

### Click Actions
| Method | Description |
|--------|-------------|
| `Click(search)` | Single click on element |
| `DoubleClick(search)` | Double-click on element |
| `TripleClick(search)` | Triple-click on element |
| `Hold(search, duration)` | Press and hold |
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
| `Drag(search, delta, duration, holdTime)` | Drag by offset (0.5s hold, 1s drag default) |
| `DragTo(source, target, duration, holdTime)` | Drag to element |
| `DragFromTo(from, to, duration, holdTime)` | Drag between positions |
| `DragSlider(search, from, to, duration, holdTime)` | Drag slider |
| `Scroll(search, delta)` | Scroll wheel input |
| `Swipe(search, direction)` | Swipe gesture |

[[Drag Actions]] - Full documentation

### ScrollTo Operations
| Method | Description |
|--------|-------------|
| `ScrollTo(scrollView, target)` | Scroll to make target visible using drag input |
| `ScrollToAndClick(scrollView, target)` | Scroll to target and click it |

ScrollTo automatically:
- Detects scroll direction from target position relative to viewport
- Supports horizontal, vertical, and diagonal (2D) scrolling
- Uses drag input injection (not direct manipulation)

```csharp
// Scroll to find and reveal hidden item
await ScrollTo(Name("InventoryList"), Name("RareItem"));

// Scroll to item and click it
await ScrollToAndClick(Name("SettingsList"), Text("Advanced"));
```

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

### Assertions (NUnit)
| Pattern | Description |
|---------|-------------|
| `Assert.IsNotNull(await Find<T>(..., required: false))` | Assert element exists |
| `Assert.IsNull(await Find<T>(..., required: false))` | Assert element doesn't exist |
| `Assert.AreEqual(expected, await GetValue<string>(...))` | Assert element text matches |
| `Assert.IsTrue(await GetValue<bool>(...))` | Assert toggle is on |
| `Assert.AreEqual(expected, await GetValue<float>(...), tolerance)` | Assert slider value |
| `Assert.IsTrue(button.interactable)` | Assert interactable state |

### Wait Methods
| Method | Description |
|--------|-------------|
| `WaitFor(search)` | Wait for element to exist |
| `WaitFor(search, text)` | Wait for text match |
| `WaitFor(search, on)` | Wait for toggle state |
| `WaitForNot(search)` | Wait for element to disappear |
| `WaitFor(path)` | Wait for static path to be truthy |
| `WaitFor<T>(path, expected)` | Wait for static path value |

[[Assertions]] - Full documentation

### Reflection Access
| Method | Description |
|--------|-------------|
| `Search.Reflect(path)` | Access static fields/properties via reflection |
| `.Property(name)` | Navigate to nested property |
| `.Value` | Get raw object value |
| `.StringValue` | Get string value |
| `.BoolValue` | Get boolean value |
| `.IntValue` | Get integer value |
| `.FloatValue` | Get float value |
| `.ArrayValue` | Get array as object[] |
| `.GetValue<T>(path)` | Get typed value at sub-path |
| `.GetValue<string[]>(path)` | Get string array |
| `.GetValue<int[]>(path)` | Get int array |
| `.GetValue<float[]>(path)` | Get float array |
| `foreach (var item in Search.Reflect(arrayPath))` | Iterate over array items |

[[Reflection Access]] - Full documentation

### GameObject Manipulation
| Method | Returns | Description |
|--------|---------|-------------|
| `.Disable()` | `UniTask<ActiveState>` | Disable a GameObject (sets active to false) |
| `.Enable()` | `UniTask<ActiveState>` | Enable a GameObject (sets active to true, finds inactive) |
| `.Freeze()` | `UniTask<FreezeState>` | Freeze rigidbodies (zero velocity + kinematic) |
| `.Teleport(Vector3)` | `UniTask<PositionState>` | Move transform to world position instantly |
| `.NoClip()` | `UniTask<ColliderState>` | Disable all colliders (pass through objects) |
| `.Clip()` | `UniTask<ColliderState>` | Enable all colliders (restore collisions) |

[[GameObject Manipulation]] - Full documentation

## Basic Test Structure

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class LoginTests
{
    [Test]
    public async Task Login_WithValidCredentials_Succeeds()
    {
        await LoadScene("LoginScene");

        // Navigate
        await Click(Text("Login"));

        // Input
        await TextInput(Adjacent("Username:"), "testuser");
        await TextInput(Adjacent("Password:"), "password");

        // Submit
        await Click(Text("Submit"));

        // Verify
        await WaitFor(Name("Dashboard"), seconds: 10);
    }
}
```

## Input Injection

All actions use Unity Input System injection for realistic interaction:

- Mouse clicks are real pointer events
- Keyboard input triggers actual key events
- Touch gestures simulate real touch input

This ensures tests exercise the same code paths as real user interaction.

## Input Visualization

Visual feedback is **enabled by default** to show where clicks, drags, and touches occur. Disable if needed:

```csharp
InputVisualizer.Enabled = false;  // Disable visualization
```

The visualizer shows:
- **Cursor icons** - Mouse cursor or finger icon at pointer position
- **Click ripples** - Expanding circles on click/tap
- **Trails** - Fading path showing pointer movement during drags
- **Scroll indicators** - Up/down arrows during scroll

The visualizer uses OnGUI rendering, so it works regardless of camera setup or render pipeline (Built-in, URP, HDRP).

## Receiver Logging

Actions that use Search (Click, DoubleClick, TripleClick, Hold, Drag, DragTo, Scroll, Type) automatically log which GameObjects at the target position have event handler interfaces. This helps debug why clicks might not work as expected.

Example log output:
```
Click(Name("MyButton")) completed: 'MyButton' at (500,300) - receivers: Canvas/Panel/MyButton
```

For position-based "At" methods (ClickAt, DragFromTo, etc.), use the optional `requireReceivers` parameter:
```csharp
await ClickAt(new Vector2(0.5f, 0.5f), requireReceivers: true);
```

## Async/Await Pattern

All actions are async and should be awaited:

```csharp
// Correct
await Click(Name("Button"));
await TextInput(Name("Input"), "text");

// Wrong - don't forget await
Click(Name("Button"));  // Fire and forget - may cause race conditions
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
var element = await Find<Button>(Text("Optional"), required: false);
if (element != null)
{
    await Click(Text("Optional"));
}
```

## Related Pages

- [[Click Actions]]
- [[Text Input]]
- [[Drag Actions]]
- [[Gesture Input]]
- [[Wait and Find]]
- [[Assertions]]
- [[Reflection Access]]
- [[GameObject Manipulation]]
- [[Search Queries]]
