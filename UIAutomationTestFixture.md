# UIAutomationTestFixture

`UIAutomationTestFixture` is the base class for UI automation tests. It follows Unity's `InputTestFixture` pattern with explicit `Setup()`/`TearDown()` lifecycle management. It handles input system configuration, hardware isolation, and settings save/restore automatically.

> **Note:** The entire UIAutomation API is wrapped in `#if UNITY_INCLUDE_TESTS`. It compiles in the Editor and in test player builds, but is stripped from regular player builds. This prevents IL2CPP linker errors from NUnit references in production.

## Basic Usage

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class MyTests : UIAutomationTestFixture
{
    [Test]
    public async Task MyTest()
    {
        await LoadScene("MainMenu");
        await Click(Text("Play"));
    }
}
```

## What It Does

Before the first test (`RunStarted`):
- Sets `Application.runInBackground = true` so tests keep running when the editor loses focus

On `SetUp()`:
- Saves original `InputSystem.settings` for restoration
- Configures `InputSystem.settings` for background/editor input behavior
- Creates virtual input devices (mouse, keyboard, touchscreen)
- Disables hardware input so only simulated input reaches the game
- Enables unobserved exception capture

On `TearDown()`:
- Re-enables hardware input devices
- Removes virtual devices
- Restores original `InputSystem.settings`
- Disables exception capture

After all tests (`RunFinished`):
- Restores original `Application.runInBackground` value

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

### Exception Capture

Capture exceptions from fire-and-forget Tasks (enabled by default):

```csharp
// Check captured exceptions in your test
var exceptions = CapturedExceptions;
Assert.IsEmpty(exceptions, "No background exceptions should occur");
```

Override `CaptureUnobservedException` to disable:
```csharp
protected override bool CaptureUnobservedException => false;
```

### Persistent Data Helpers

```csharp
// Clear all persistent data files
ClearPersistentFiles();

// Check/read/write/delete specific files
if (PersistentFileExists("saves/save1.json"))
{
    var content = ReadPersistentFile("saves/save1.json");
}
WritePersistentFile("config.json", jsonContent);
DeletePersistentFile("saves/save1.json");
```

## Virtual Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `CaptureUnobservedException` | `bool` | `true` | Capture unobserved Task exceptions |
| `DisableHardwareInput` | `bool` | `true` | Disable hardware, use only virtual devices |

## Methods

| Method | Description |
|--------|-------------|
| `LoadScene(string, float minFps = 20f)` | Load a scene and wait for stable frame rate |
| `ClearPersistentFiles()` | Clear all files in `persistentDataPath` |
| `PersistentFileExists(string)` | Check if a persistent file exists |
| `ReadPersistentFile(string)` | Read persistent file as text |
| `WritePersistentFile(string, string)` | Write text to persistent file |
| `DeletePersistentFile(string)` | Delete a persistent file |

## Migration from UITestBase

If upgrading from a previous version:

1. Replace `using ODDGames.UIAutomation.Testing;` with `using ODDGames.UIAutomation;`
2. Change `UITestBase` to `UIAutomationTestFixture` in class declarations
3. Remove any `ODDGames.UIAutomation.Testing` references from your `.asmdef` files

## See Also

- [[Creating Your First Test]]
- [[Test Attributes]]
- [[Best Practices]]
