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

All test files should include the static import for ActionExecutor:

```csharp
using NUnit.Framework;
using System.Threading.Tasks;
using static ODDGames.UIAutomation.ActionExecutor;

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
[Test] public async Task Login_WithValidCredentials_ShowsMainMenu() { }
[Test] public async Task Login_WithInvalidPassword_ShowsErrorMessage() { }
[Test] public async Task Login_WithEmptyFields_ShowsValidationError() { }

// Avoid - tests multiple scenarios
[Test]
public async Task LoginTest()
{
    // Tests valid login
    // Then tests invalid login
    // Then tests empty fields
    // Hard to maintain, unclear what failed
}
```

### Arrange-Act-Assert Pattern

Structure tests clearly:

```csharp
[Test]
public async Task UserCanLogin()
{
    // Arrange - get to starting state
    await EnsureSceneLoaded("LoginScene");
    await Click(Text("Login"));

    // Act - perform the action being tested
    await TextInput(Adjacent("Username:"), "testuser");
    await TextInput(Adjacent("Password:"), "password");
    await Click(Text("Submit"));

    // Assert - verify the result
    await WaitFor(Name("Dashboard"), seconds: 10);
}
```

## Waiting

### Always Wait for UI

Never assume UI is ready immediately:

```csharp
// Good
await Click(Text("Open Dialog"));
await WaitFor(Name("Dialog"), seconds: 5);
await Click(Text("Confirm"));

// Bad - race condition
await Click(Text("Open Dialog"));
await Click(Text("Confirm"));
```

### Use Appropriate Timeouts

Different operations need different timeouts:

```csharp
// Fast UI transitions
await WaitFor(Name("Menu"), seconds: 2);

// Network operations
await WaitFor(Name("DataLoaded"), seconds: 30);

// Scene loads
await WaitFor(Name("GameplayUI"), seconds: 60);
```

### Wait for Conditions, Not Time

```csharp
// Good - waits for actual condition
await WaitFor(
    Text("Submit").With<Button>(b => b.interactable),
    seconds: 10
);

// Bad - arbitrary fixed wait
await Wait(seconds: 2);
await Click(Text("Submit"));
```

## Maintainability

### Keep Tests Independent

Tests should not depend on other tests:

```csharp
// Good - each test sets up its own state
[Test]
public async Task ViewProfile_ShowsUserInfo()
{
    await EnsureSceneLoaded("MainScene");
    await Login("testuser", "password");
    await Click(Text("Profile"));
    await WaitFor(Text("testuser"));
}

// Bad - depends on previous test
[Test]
public async Task EditProfile_UpdatesName()
{
    // Assumes ViewProfile test ran first and we're already on profile page
    await Click(Text("Edit"));
}
```

### Extract Common Actions

Create helper methods for repeated sequences:

```csharp
[TestFixture]
public class GameTests
{
    private async Task Login(string user, string pass)
    {
        await Click(Text("Login"));
        await TextInput(Adjacent("Username:"), user);
        await TextInput(Adjacent("Password:"), pass);
        await Click(Text("Submit"));
        await WaitFor(Name("Dashboard"), seconds: 10);
    }

    private async Task Logout()
    {
        await Click(Text("Menu"));
        await Click(Text("Logout"));
        await WaitFor(Name("LoginScreen"), seconds: 5);
    }

    [Test]
    public async Task UserCanLoginAndLogout()
    {
        await EnsureSceneLoaded("MainScene");
        await Login("testuser", "password");
        await Logout();
    }
}
```

### Use Descriptive Names

```csharp
// Good - clear what's being tested
[Test]
public async Task AddToCart_FromProductPage_IncreasesCartCount() { }

// Bad - unclear
[Test]
public async Task CartTest1() { }
```

## Performance

### Don't Over-Wait

Use just enough wait time:

```csharp
// Good - reasonable timeout with early exit
await WaitFor(Name("Panel"), seconds: 5);

// Wasteful - always waits full duration
await Wait(seconds: 5);
```

### Parallel Independent Actions

When actions don't depend on each other, they can run concurrently in the UI but tests should still be sequential to ensure proper observation.

## Error Handling

### Check for Optional Elements

```csharp
// Handle optional tutorial popup
var tutorial = await Find<Transform>(
    Name("TutorialPopup"),
    required: false,
    searchTime: 2
);
if (tutorial != null)
{
    await Click(Text("Close"));
}
```

### Fail with Clear Messages

Let the framework's timeout messages help debugging - they include what was being searched for.

## Related Pages

- [[Creating Your First Test]]
- [[Search Queries]]
- [[Test Recording]]
