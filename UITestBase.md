# UITestBase

`UITestBase` is an optional base class that provides common test utilities. While you can use `ActionExecutor` methods directly with `using static`, inheriting from `UITestBase` provides additional features for test setup, recovery, and state management.

## Basic Usage

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class MyTests : UITestBase
{
    [Test]
    public async Task MyTest()
    {
        await LoadScene("MainMenu");
        await Click(Text("Play"));
    }
}
```

## Features

### Scene Loading

```csharp
// Load a scene and wait for initialization (waits for stable frame rate)
await LoadScene("MainMenu");

// Specify a minimum FPS threshold (default is 20 FPS)
await LoadScene("MainMenu", minFps: 30f);
```

### Test Data Restoration

Restore game state from a zip file in Resources. Useful for starting tests from a specific save state.

```csharp
[Test]
public async Task TestFromSaveGame()
{
    // Load test data BEFORE loading the scene
    await ActionExecutor.LoadTestData("TestData/Level5Save");
    await LoadScene("Game");

    // Test runs with Level 5 unlocked, specific inventory, etc.
}
```

The zip file can contain:
- `files/` folder - Extracted to `Application.persistentDataPath`
- `playerprefs.json` - Restored to PlayerPrefs

### Recovery Handler

Handle unexpected dialogs or obstacles that might block your test:

```csharp
[SetUp]
public void Setup()
{
    // Automatically dismiss common dialogs
    RecoveryHandler = async () =>
    {
        if (await TryClick(Text("OK"), timeout: 0.5f))
            return true;
        if (await TryClick(Text("Skip"), timeout: 0.5f))
            return true;
        return false;
    };
}
```

The recovery handler is called when an action times out looking for an element.

### Exception Capture

Capture exceptions from fire-and-forget Tasks:

```csharp
[SetUp]
public void Setup()
{
    CaptureUnobservedExceptions = true;
}

[TearDown]
public void TearDown()
{
    // Check if any background tasks threw exceptions
    foreach (var ex in CapturedExceptions)
    {
        Debug.LogError($"Unobserved exception: {ex}");
    }
    ClearCapturedExceptions();
}
```

### Action Interval

Set a delay between actions for debugging or slower test execution:

```csharp
Interval = 500; // 500ms delay between actions
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `Interval` | `int` | Milliseconds to wait between actions |
| `RecoveryHandler` | `Func<Task<bool>>` | Called when actions fail to find elements |
| `CaptureUnobservedExceptions` | `bool` | Whether to capture Task exceptions |
| `CapturedExceptions` | `IReadOnlyList<Exception>` | List of captured exceptions |
| `IgnoreErrorLogs` | `bool` | If `true` (default), error logs do not fail tests via `LogAssert` |

## Methods

| Method | Description |
|--------|-------------|
| `LoadScene(string, float minFps = 20f)` | Load a scene and wait for stable frame rate before continuing |
| `LoadTestData(string, bool)` | Load test data from a Resources zip (static on ActionExecutor) |
| `ClearCapturedExceptions()` | Clear the captured exceptions list |
| `LogPersistentDataState()` | Log contents of persistentDataPath (debugging) |

## Inherited Static Methods

When using `using static ODDGames.UIAutomation.ActionExecutor`, you also get access to all ActionExecutor methods:

- `Click()`, `DoubleClick()`, `TripleClick()`, `Hold()`
- `Type()`, `TypeText()`, `PressKey()`, `HoldKey()`
- `Drag()`, `DragTo()`, `Scroll()`, `ScrollTo()`
- `Swipe()`, `Pinch()`, `Rotate()`, `TwoFingerSwipe()`
- `Wait()`, `WaitFor()`, `Find()`, `FindAll()`
- `Name()`, `Text()`, `Type<T>()`, `Path()`, etc. (search builders)

## See Also

- [[Creating Your First Test]]
- [[Test Attributes]]
- [[Best Practices]]
