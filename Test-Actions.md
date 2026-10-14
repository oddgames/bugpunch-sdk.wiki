# Test Actions

Overview of every action on `ActionExecutor`. All of them are `static` and `async`; import them with `using static ODDGames.BugpunchSdk.ActionExecutor;`.

Search-based actions take a `Search` (`Name("…")`, `Text("…")`, `Type<T>()`, `Adjacent("…")`, …) plus optional `searchTime` (seconds to wait for the element; `-1` means `DefaultSearchTime`, 10 s) and `index` (which match to use when several are found).

## Action Categories

### Click Actions
| Method | Description |
|--------|-------------|
| `Click(search)` | Single click on element |
| `DoubleClick(search)` | Double-click on element |
| `TripleClick(search)` | Triple-click on element |
| `Hold(search, seconds)` | Press and hold |
| `ClickAt(xPercent, yPercent)` | Click a normalized screen position |
| `ClickDropdown(search, index / label)` | Open a dropdown and pick an option |
| `ClickSlider(search, normalizedValue)` | Click a slider at a position |

[[Click Actions]] - Full documentation

### Text Input
| Method | Description |
|--------|-------------|
| `TextInput(search, text, seconds, pressEnter)` | Replace an input field's text |
| `Type(search, text, clearFirst, pressEnter)` | Type into a field, optionally appending |
| `TypeText(text)` | Type into whichever field has focus |
| `PressKey(key)` | Press a single key (`Key`, `KeyCode`, `char` or name) |
| `PressKeys(text)` | Press one key per character |
| `HoldKey(key, duration)` / `HoldKeys(duration, keys...)` | Hold keys down |

[[Text Input]] - Full documentation

### Drag and Scroll
| Method | Description |
|--------|-------------|
| `Drag(search, direction, duration, searchTime, index, holdTime)` | Drag by a pixel offset |
| `DragTo(from, to, duration, searchTime, holdTime)` | Drag one element onto another |
| `DragFromTo(start, end, duration, holdTime)` | Drag between screen positions |
| `DragSlider(search, fromValue, toValue, duration)` | Drag a slider handle |
| `SetSlider(search, value)` / `SetScrollbar(search, value)` | Set a slider / scrollbar value |
| `Scroll(search, delta)` / `Scroll(search, direction, amount)` | Scroll-wheel or directional scroll |
| `ScrollTo(scrollView, target)` | Drag a ScrollRect until the target is visible |
| `ScrollToAndClick(scrollView, target)` | ScrollTo, then click the target |

[[Drag Actions]] - Full documentation

### Gesture Input
| Method | Description |
|--------|-------------|
| `Swipe(search, direction)` | One-finger swipe |
| `Pinch(search, scale)` | Two-finger pinch |
| `Rotate(search, degrees)` | Two-finger rotation |
| `TwoFingerSwipe(search, direction)` | Two-finger swipe |

[[Gesture Input]] - Full documentation

### Wait and Find
| Method | Description |
|--------|-------------|
| `Find<T>(search)` | Find a component on a matching element |
| `FindAll<T>(search)` | Find components on all matching elements |
| `FindItems(container)` | Find a list/scroll view and its child items |
| `Wait(seconds)` | Wait a fixed time |
| `WaitFor(search)` | Wait for an element to exist |
| `WaitFor(search, expectedText)` | Wait for an element's text |
| `WaitForNot(search)` | Wait for an element to disappear |
| `WaitFor(path)` / `WaitFor<T>(path, expected)` | Wait on a reflection path |
| `WaitFor(() => condition)` | Wait for any condition |
| `SceneChange()` | Wait for the active scene to change |
| `WaitForStableFrameRate()` / `WaitFramerate(fps)` | Wait for frame rate |

[[Wait and Find]] - Full documentation

### Assertions (NUnit)
| Pattern | Description |
|---------|-------------|
| `Assert.IsNotNull(await Find<T>(..., throwIfMissing: false))` | Assert element exists |
| `Assert.IsFalse(await Name("X").Exists(1f))` | Assert element doesn't exist |
| `Assert.AreEqual(expected, await GetValue<string>(...))` | Assert element text |
| `Assert.IsTrue(await GetValue<bool>(...))` | Assert toggle is on |
| `Assert.AreEqual(expected, await GetValue<float>(...), tolerance)` | Assert slider value |
| `Assert.AreEqual(expected, GetValue<int>("Type.Member"))` | Assert game state via reflection |

[[Assertions]] - Full documentation

### Reflection Access
| Method | Description |
|--------|-------------|
| `Reflect(path)` / `Search.Reflect(path)` | Resolve a static path to a value |
| `.Property(name)` | Navigate to a field or property |
| `.Component<T>()` | Get a component from a resolved GameObject/Component |
| `.Index(i)` / `[i]` / `["key"]` | Array, list and dictionary access |
| `.Invoke(method, args)` / `.InvokeAsync(...)` | Call methods |
| `.Value` / `.GetValue<T>(subPath)` | Read values |
| `.SetValue(value)` | Write a field or property |
| `Static(path)` | Iterable wrapper with `StringValue`, `IntValue`, `FloatValue`, `BoolValue` |

[[Reflection Access]] - Full documentation

### GameObject Manipulation
| Method | Returns | Description |
|--------|---------|-------------|
| `.Disable()` | `Task<Search.ActiveState>` | Deactivate a GameObject |
| `.Enable()` | `Task<Search.ActiveState>` | Activate a GameObject (finds inactive ones) |
| `.Freeze()` | `Task<Search.FreezeState>` | Zero velocity + make Rigidbodies kinematic |
| `.Teleport(Vector3)` | `Task<Search.PositionState>` | Move transform to a world position |
| `.NoClip()` | `Task<Search.ColliderState>` | Disable colliders |
| `.Clip()` | `Task<Search.ColliderState>` | Enable colliders |

[[GameObject Manipulation]] - Full documentation

### Exploration and Diagnostics
| Method | Description |
|--------|-------------|
| `RandomClick(filter)` / `RandomClickExcept(...)` | Click a random interactable element |
| `AutoExploreForSeconds(s)` / `AutoExploreForActions(n)` / `AutoExploreUntilDeadEnd()` | Monkey-test the UI |
| `NavigateToMainMenu(identifier)` | Click back/close buttons until a menu appears |
| `Screenshot(filename)` | Save a PNG to `persistentDataPath` |
| `Snapshot(maxDepth)` | Capture a detailed hierarchy snapshot ([[Test Report]]) |

## Basic Test Structure

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine.SceneManagement;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class LoginTests
{
    [Test]
    public async Task Login_WithValidCredentials_Succeeds()
    {
        await SceneManager.LoadSceneAsync("LoginScene");

        // Navigate
        await Click(Text("Login"));

        // Input
        await TextInput(Adjacent("Username:"), "testuser");
        await TextInput(Adjacent("Password:"), "password");

        // Submit
        await Click(Text("Submit"));

        // Verify
        await WaitFor(Name("Dashboard"), timeout: 10);
    }
}
```

## Input Injection

All actions inject events through the Unity Input System using virtual devices the SDK adds (`UIAutomation_Mouse`, `UIAutomation_Keyboard`, `UIAutomation_Touchscreen`):

- Clicks are real pointer down/up events
- Keyboard input is real key events
- Gestures are real multi-touch events

This exercises the same code paths as a player. The exception is text entry: `TMP_InputField` doesn't read Input System text events, so `TextInput` / `Type` click to focus the field and then set its text directly.

## Global Settings

| Property | Default | Description |
|----------|---------|-------------|
| `DefaultSearchTime` | `10` | Seconds a search-based action waits when `searchTime` is `-1` |
| `Interval` | `50` | Milliseconds of delay after each action |
| `PollInterval` | `100` | Milliseconds between polls in `WaitFor(condition)` / `SceneChange` |
| `DebugMode` | `false` | Multiplies intervals by `DebugIntervalMultiplier` (3) and logs verbosely |
| `ShowInputOverlay` | `true` | Draw clicks, drags and touches on screen |
| `BeforeAction` | `null` | `Func<string, Task>` run before every action (e.g. dismiss popups) |

```csharp
DefaultSearchTime = 5f;
BeforeAction = async actionName =>
{
    // Close a "Rate Us" popup if one appeared
    if (await Name("RateUsDialog").Exists(0.1f))
        await Click(Name("CloseButton"));
};
```

## Input Visualization

Visual feedback is **enabled by default** and shows where clicks, drags and touches land. Disable it with:

```csharp
ShowInputOverlay = false;  // same as InputVisualizer.Enabled = false
```

The visualizer draws:
- **Cursor icons** - mouse cursor or finger icon at the pointer position
- **Click ripples** - expanding circles on click/tap
- **Trails** - fading path showing pointer movement during drags
- **Scroll indicators** - arrows during scroll

It renders with `OnGUI`, so it works regardless of camera setup or render pipeline (Built-in, URP, HDRP).

## Receiver Logging

Position-based actions (`ClickAt`, `DoubleClickAt`, `TripleClickAt`, `HoldAt`, `DragFromTo`, `Drag(direction)`) can report which GameObjects at that position implement pointer/drag handlers. Pass `requireReceivers: true`:

```csharp
await ClickAt(new Vector2(0.5f, 0.5f), requireReceivers: true);
```

Example log output:
```
DONE [0.00s] ClickAt((960,540)) -> receivers: Canvas/Panel/MyButton
```

For searches, chain `.RequiresReceiver()` to only match elements that actually receive input at their screen position; failure messages then list the receivers found.

## Async/Await Pattern

All actions are async and must be awaited:

```csharp
// Correct
await Click(Name("Button"));
await TextInput(Name("Input"), "text");

// Wrong - fire and forget, the next line runs before the click happens
_ = Click(Name("Button"));
```

## Error Handling

When an action can't complete (element not found within `searchTime`, element off-screen, wait timed out) it logs a red `FAILED` line and throws `ActionExecutor.BugpunchTestFailureException`:

```csharp
try
{
    await Click(Name("NonExistentButton"), searchTime: 2);
}
catch (BugpunchTestFailureException ex)
{
    Debug.Log($"Could not click: {ex.Message}");
}
```

The `FAILED` line is a `Debug.LogError`, so a test that expects the failure should also call `LogAssert.Expect(LogType.Error, …)`.

For optional elements, don't use try/catch — ask without throwing:

```csharp
var element = await Find<Button>(Text("Optional"), throwIfMissing: false, seconds: 2);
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
