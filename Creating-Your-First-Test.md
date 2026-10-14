# Creating Your First Test

Step-by-step guide to creating and running your first Bugpunch UI test.

## Test Structure

Bugpunch tests are ordinary Unity Test Framework PlayMode tests written as `async Task` methods. There is no special base class or attribute to inherit — just NUnit plus the static `ActionExecutor` helpers:

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine.SceneManagement;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class MyTests
{
    [Test]
    public async Task MyFirstTest()
    {
        await SceneManager.LoadSceneAsync("MainMenuScene");
        await Click(Name("PlayButton"));
        await WaitFor(Name("GameHUD"), timeout: 5);
    }
}
```

## Understanding `using static`

The `using static ODDGames.BugpunchSdk.ActionExecutor;` directive imports all static members directly into your test class. This means you can write:

```csharp
// With 'using static' - clean and readable
await Click(Name("Button"));
await TextInput(Adjacent("Username:"), "test");
await WaitFor(Text("Welcome"), timeout: 5);
```

Instead of:

```csharp
// Without 'using static' - verbose
await ActionExecutor.Click(ActionExecutor.Name("Button"));
await ActionExecutor.TextInput(ActionExecutor.Adjacent("Username:"), "test");
await ActionExecutor.WaitFor(ActionExecutor.Text("Welcome"), timeout: 5);
```

The static import gives you direct access to:
- **Search helpers**: `Name()`, `Text()`, `Type<T>()`, `Adjacent()`, `Near()`, `Path()`, `Tag()`, `Texture()`, `Any()`, `Reflect()`
- **Actions**: `Click()`, `DoubleClick()`, `Hold()`, `TextInput()`, `Type()`, `Drag()`, `DragTo()`, `Swipe()`, `Scroll()`, `ScrollTo()`
- **Waits**: `Wait()`, `WaitFor()`, `WaitForNot()`, `SceneChange()`, `WaitForStableFrameRate()`
- **Finders**: `Find<T>()`, `FindAll<T>()`, `FindItems()`, `GetValue<T>()`

Every action takes a `Search`. Strings are not converted to searches implicitly — write `Click(Text("Play"))` or `Click(Name("PlayButton"))`, not `Click("Play")`.

## 1. Create the Test Script

Create a new C# script in your project's `Assets/Tests/PlayMode/` folder:

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class MyFirstTests
{
    [Test]
    public async Task MyFirstTest()
    {
        Debug.Log("Test started!");
        await Wait(1f);
        Debug.Log("Test completed!");
    }
}
```

## 2. Set Up Test Assembly

Create `Assets/Tests/PlayMode/Tests.asmdef` referencing:
- `UnityEngine.TestRunner`
- `Unity.InputSystem`
- `Unity.TextMeshPro`

and add `UNITY_INCLUDE_TESTS` to its define constraints. The Bugpunch runtime DLL is auto-referenced, so it does not need to be listed. See [[Installation#test-assembly]] for a full example.

## 3. Run the Test

1. Open **Window > General > Test Runner**
2. Select the **PlayMode** tab
3. Click **Run All** or select your test and click **Run Selected**

## Basic Test Example

A test that navigates a menu:

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine.SceneManagement;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class NavigationTests
{
    [Test]
    public async Task UserCanAccessSettings()
    {
        await SceneManager.LoadSceneAsync("MainMenuScene");
        await WaitForStableFrameRate();

        // Click the Settings button
        await Click(Name("SettingsButton"));

        // Wait for Settings panel to appear
        await WaitFor(Name("SettingsPanel"), timeout: 5);

        // Click Back to return
        await Click(Name("BackButton"));

        // Verify we're back at main menu
        await WaitFor(Name("MainMenu"), timeout: 5);
    }
}
```

## Form Input Example

A test that fills out a form:

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine.SceneManagement;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class FormTests
{
    [Test]
    public async Task UserCanSubmitContactForm()
    {
        await SceneManager.LoadSceneAsync("ContactScene");

        // Navigate to form
        await Click(Name("ContactUsButton"));

        // Fill out fields using adjacent labels
        await TextInput(Adjacent("Name:"), "John Doe");
        await TextInput(Adjacent("Email:"), "john@example.com");
        await TextInput(Adjacent("Message:"), "Hello world!");

        // Submit
        await Click(Name("SendButton"));

        // Verify success
        await WaitFor(Text("Message sent!"), timeout: 10);
    }
}
```

## Test Structure Best Practices

### 1. Clear Test Names

Use descriptive names that explain the scenario:

```csharp
[Test]
public async Task Login_WithValidCredentials_ShowsMainMenu() { }

[Test]
public async Task Login_WithInvalidPassword_ShowsErrorMessage() { }
```

### 2. One Scenario Per Test

Keep tests focused on a single user flow:

```csharp
// Good - single focused scenarios
public async Task AddItemToCart_IncreasesCartCount() { }
public async Task RemoveItemFromCart_DecreasesCartCount() { }
public async Task Checkout_WithEmptyCart_ShowsWarning() { }

// Avoid - multiple scenarios in one test
public async Task CartTests() { }  // Does too many things
```

### 3. Wait for Async UI

Every action already waits (up to `DefaultSearchTime`, 10 s) for its target to appear and settle, so a click on a dialog button that is still animating in is safe. Add an explicit `WaitFor` when the *next* step depends on something that isn't the next action's target:

```csharp
await Click(Name("OpenDialogButton"));
await WaitFor(Name("Dialog"), timeout: 5);   // dialog must be fully open
await Click(Name("ConfirmButton"));
```

## Setup and Teardown

Use NUnit's setup attributes for common setup. `CaptureUnobservedExceptions` records exceptions thrown by fire-and-forget tasks so a test can assert none happened:

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.SceneManagement;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class GameplayTests
{
    [SetUp]
    public void SetUp()
    {
        // Reset game state before each test
        PlayerPrefs.DeleteAll();
        CaptureUnobservedExceptions = true;
        ClearCapturedExceptions();
    }

    [TearDown]
    public void TearDown()
    {
        CaptureUnobservedExceptions = false;
    }

    [Test]
    public async Task SomeTest()
    {
        await SceneManager.LoadSceneAsync("GameScene");
        await Click(Name("StartButton"));
        Assert.IsEmpty(CapturedExceptions);
    }
}
```

To share this across fixtures, see the [[UIAutomationTestFixture]] base-class pattern.

## Debugging Tests

Every action writes `START` / `DONE` / `FAILED` lines to the Unity console, and searches log what they matched, so the console already shows the test flow. For a slower, more visible run:

```csharp
DebugMode = true;          // 3x slower intervals + verbose search logging
ShowInputOverlay = true;   // draw clicks, drags and touches on screen (on by default)
```

When an action fails it throws `ActionExecutor.BugpunchTestFailureException` with the search description and timeout, which the Test Runner reports as the failure.

## Next Steps

- [[Search Queries]] - Learn element finding strategies
- [[Test Actions]] - All available test actions
- [[Best Practices]] - Writing maintainable tests
