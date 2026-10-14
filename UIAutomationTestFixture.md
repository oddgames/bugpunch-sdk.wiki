# UIAutomationTestFixture

> **Not part of the package.** `UIAutomationTestFixture` is the base class the Bugpunch SDK uses for its *own* PlayMode tests. It is not shipped in `au.com.oddgames.bugpunch`, so `class MyTests : UIAutomationTestFixture` will not compile in your project. Plain NUnit fixtures work fine — see [[Creating Your First Test]]. If you want shared setup, copy the base class below into your test assembly.

## What the SDK's Own Fixture Does

The SDK's internal fixture, on every test:

- Creates a fallback camera when the scene has none
- Starts a diagnostic session (see [[Test Report]])
- Enables unobserved-exception capture (`ActionExecutor.CaptureUnobservedExceptions`)
- Isolates input: creates virtual mouse/keyboard/touchscreen devices and disables hardware devices so only injected input reaches the game

and reverses all of it in `TearDown`. The diagnostic session and the input isolation use SDK APIs that are **internal** in v0.8.227, so a copy in your project can only reproduce the camera, exception capture, scene loading and file helpers. Actions still work without isolation — injected events go through virtual devices the SDK creates on demand — but real mouse movement during a run can interfere.

## Copy-In Base Class

Everything in this class uses public SDK API:

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.SceneManagement;
using ODDGames.BugpunchSdk;

public abstract class UIAutomationTestFixture
{
    Camera _fixtureCamera;

    /// <summary>Override to return false to leave unobserved-exception capture off.</summary>
    protected virtual bool CaptureUnobservedException => true;

    [SetUp]
    public virtual void SetUp()
    {
        // Screenshots and recordings need a camera even in an empty test scene.
        if (Camera.allCamerasCount == 0)
        {
            var camGO = new GameObject("TestCamera");
            _fixtureCamera = camGO.AddComponent<Camera>();
            _fixtureCamera.clearFlags = CameraClearFlags.SolidColor;
            _fixtureCamera.backgroundColor = Color.black;
            _fixtureCamera.depth = -100;
        }

        if (CaptureUnobservedException)
        {
            ActionExecutor.CaptureUnobservedExceptions = true;
            ActionExecutor.ClearCapturedExceptions();
        }
    }

    [TearDown]
    public virtual void TearDown()
    {
        if (CaptureUnobservedException)
            ActionExecutor.CaptureUnobservedExceptions = false;

        if (_fixtureCamera != null)
        {
            UnityEngine.Object.DestroyImmediate(_fixtureCamera.gameObject);
            _fixtureCamera = null;
        }
    }

    /// <summary>Loads a scene and waits for the frame rate to settle (skip with minFps = 0).</summary>
    protected async Task LoadScene(string sceneName, float minFps = 20f)
    {
        await SceneManager.LoadSceneAsync(sceneName);
        if (minFps > 0)
            await ActionExecutor.WaitForStableFrameRate(minFps);
        else
            await Async.DelayFrames(3);
    }

    protected IReadOnlyList<Exception> CapturedExceptions => ActionExecutor.CapturedExceptions;

    /// <summary>Deletes everything under Application.persistentDataPath (PlayerPrefs are untouched).</summary>
    protected void ClearPersistentFiles()
    {
        var root = Application.persistentDataPath;
        if (!Directory.Exists(root)) return;
        foreach (var file in Directory.GetFiles(root, "*", SearchOption.AllDirectories))
            File.Delete(file);
        foreach (var dir in Directory.GetDirectories(root))
            Directory.Delete(dir, true);
    }

    protected static bool PersistentFileExists(string relativePath) =>
        File.Exists(System.IO.Path.Combine(Application.persistentDataPath, relativePath));

    protected static string ReadPersistentFile(string relativePath) =>
        File.ReadAllText(System.IO.Path.Combine(Application.persistentDataPath, relativePath));

    protected static void WritePersistentFile(string relativePath, string content)
    {
        var fullPath = System.IO.Path.Combine(Application.persistentDataPath, relativePath);
        Directory.CreateDirectory(System.IO.Path.GetDirectoryName(fullPath));
        File.WriteAllText(fullPath, content);
    }

    protected static void DeletePersistentFile(string relativePath)
    {
        var fullPath = System.IO.Path.Combine(Application.persistentDataPath, relativePath);
        if (File.Exists(fullPath)) File.Delete(fullPath);
    }
}

// Using it: derive your fixtures from the base class.
[TestFixture]
public class MenuTests : UIAutomationTestFixture
{
    [Test]
    public async Task PlayOpensLevelSelect()
    {
        await LoadScene("MainMenu");
        await ActionExecutor.Click(ActionExecutor.Text("Play"));
        await ActionExecutor.WaitFor(ActionExecutor.Name("LevelSelect"));
        Assert.IsEmpty(CapturedExceptions, "No background exceptions should occur");
    }
}
```

In your own test files add `using static ODDGames.BugpunchSdk.ActionExecutor;` and write `await Click(Text("Play"));` directly.

## Test Data Restoration

`ActionExecutor.LoadTestData` restores game state from a zip stored as a `TextAsset` in `Resources/`. Call it before loading the scene that reads the save:

```csharp
// Resources/TestData/Level5Save.bytes (a zip renamed to .bytes)
await LoadTestData("TestData/Level5Save");
await UnityEngine.SceneManagement.SceneManager.LoadSceneAsync("Game");
```

The zip can contain:
- `files/` - extracted to `Application.persistentDataPath`
- `playerprefs.json` - restored to `PlayerPrefs`

Pass `clearFiles: false` to keep existing persistent files instead of wiping them first.

## Exception Capture

With `CaptureUnobservedExceptions = true`, exceptions from fire-and-forget `Task`s are collected in `CapturedExceptions` instead of disappearing:

```csharp
CaptureUnobservedExceptions = true;
ClearCapturedExceptions();

// ... run the test ...

Assert.IsEmpty(CapturedExceptions, "No background exceptions should occur");
```

## See Also

- [[Creating Your First Test]]
- [[Test Attributes]]
- [[Best Practices]]
