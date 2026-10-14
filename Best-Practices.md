# Best Practices

Guidelines for writing maintainable, reliable UI tests.

## Element Finding

### Prefer Text Over Names

Text is user-visible and less likely to change arbitrarily:

```csharp
// Good - uses visible text
await Click(Text("Settings"));
await Click(Text("Save Changes"));

// Less robust - implementation detail
await Click(Name("SettingsButton_v2"));
```

Remember there is no implicit string conversion: `Click("Settings")` doesn't compile — wrap it in `Text(...)`, `Name(...)` or another search.

### Use Adjacent for Forms

Form fields are best found by their labels:

```csharp
// Good - resilient to layout changes
await TextInput(Adjacent("Email:"), "test@example.com");

// Fragile - depends on hierarchy
await TextInput(Path("Form/Row2/EmailInput"), "test@example.com");
```

### Use Name for Containers

Panels and containers should use Name:

```csharp
await WaitFor(Name("SettingsPanel"));
await WaitFor(Name("LoadingScreen"));
```

## Test Structure

### Required Imports

Every test file needs the static import for `ActionExecutor`:

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using ODDGames.BugpunchSdk;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class MyTests
{
    [Test]
    public async Task MyTest()
    {
        await Click(Text("Button"));
    }
}
```

### One Scenario Per Test

Each test should verify one thing:

```csharp
// Good - focused tests
[Test] public async Task Login_WithValidCredentials_ShowsMainMenu() { await Task.CompletedTask; }
[Test] public async Task Login_WithInvalidPassword_ShowsErrorMessage() { await Task.CompletedTask; }
[Test] public async Task Login_WithEmptyFields_ShowsValidationError() { await Task.CompletedTask; }
```

A single `LoginTest` that tries valid, invalid and empty credentials in turn is hard to maintain and doesn't tell you which case broke.

### Arrange-Act-Assert Pattern

```csharp
[Test]
public async Task UserCanLogin()
{
    // Arrange - get to the starting state
    await UnityEngine.SceneManagement.SceneManager.LoadSceneAsync("LoginScene");
    await WaitForStableFrameRate();

    // Act - perform the action being tested
    await TextInput(Adjacent("Username:"), "testuser");
    await TextInput(Adjacent("Password:"), "password");
    await Click(Text("Submit"));

    // Assert - verify the result
    await WaitFor(Name("Dashboard"), timeout: 10);
}
```

## Waiting

### Always Wait for UI

Actions already wait for their target to appear and settle (up to `DefaultSearchTime`, 10 s), so clicking a button that a dialog is about to show is safe. Add an explicit `WaitFor` when the *state* you care about isn't the next thing you click:

```csharp
await Click(Text("Open Dialog"));
await WaitFor(Name("Dialog"), timeout: 5);
await Click(Text("Confirm"));
```

### Use Appropriate Timeouts

```csharp
// Fast UI transitions
await WaitFor(Name("Menu"), timeout: 2);

// Network operations
await WaitFor(Name("DataLoaded"), timeout: 30);

// Scene loads
await WaitFor(Name("GameplayUI"), timeout: 60);
```

### Wait for Conditions, Not Time

```csharp
// Good - returns as soon as the button is interactable
await WaitFor(Text("Submit").With<Button>(b => b.interactable), timeout: 10);
await Click(Text("Submit"));

// Bad - arbitrary fixed wait, slow and still flaky
await Wait(2f);
await Click(Text("Submit"));
```

## Maintainability

### Keep Tests Independent

Each test sets up its own state (loads its scene, logs in) rather than relying on an earlier test having left the game on the right screen. NUnit does not guarantee test order unless you use `[Order]`.

### Extract Common Actions

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine.SceneManagement;
using ODDGames.BugpunchSdk;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class GameTests
{
    private async Task Login(string user, string pass)
    {
        await Click(Text("Login"));
        await TextInput(Adjacent("Username:"), user);
        await TextInput(Adjacent("Password:"), pass);
        await Click(Text("Submit"));
        await WaitFor(Name("Dashboard"), timeout: 10);
    }

    private async Task Logout()
    {
        await Click(Text("Menu"));
        await Click(Text("Logout"));
        await WaitFor(Name("LoginScreen"), timeout: 5);
    }

    [Test]
    public async Task UserCanLoginAndLogout()
    {
        await SceneManager.LoadSceneAsync("MainScene");
        await Login("testuser", "password");
        await Logout();
    }
}
```

For setup shared by many fixtures, see the copy-in base class on [[UIAutomationTestFixture]].

### Use Descriptive Names

`AddToCart_FromProductPage_IncreasesCartCount` says what failed; `CartTest1` doesn't.

## Error Handling

### Check for Optional Elements

```csharp
// Handle an optional tutorial popup without failing
if (await Name("TutorialPopup").Exists(2f))
{
    await Click(Text("Close"));
}
```

### Let Failures Explain Themselves

A failed action logs `FAILED` with the search it was running and throws `ActionExecutor.BugpunchTestFailureException`. Don't wrap actions in `try`/`catch` just to re-throw with your own message.

## Gotchas

### `Path` Name Clash

`using static ODDGames.BugpunchSdk.ActionExecutor;` imports the `Path(...)` search, which hides `System.IO.Path`. Fully qualify file paths:

```csharp
var savePath = System.IO.Path.Combine(Application.persistentDataPath, "save.json");
```

### Expected Failures and LogAssert

Because failures are logged with `Debug.LogError`, a test that deliberately triggers one must expect the log — or Unity's test runner fails it on the unexpected error. Call `LogAssert.Expect(LogType.Error, new Regex("FAILED"))` (from `UnityEngine.TestTools`) before the failing action:

```csharp
// LogAssert.Expect(...) goes here
try
{
    await Click(Name("DoesNotExist"), searchTime: 0.5f);
    Assert.Fail("Expected the click to fail");
}
catch (BugpunchTestFailureException) { }
```

### `Property` Attribute Ambiguity

`[Property]` exists in both NUnit and UnityEngine. Alias it: `using Property = NUnit.Framework.PropertyAttribute;` (see [[Test Attributes]]).

## Related Pages

- [[Creating Your First Test]]
- [[Test Actions]]
- [[Search Queries]]
- [[Wait and Find]]
