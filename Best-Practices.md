# Best Practices

Guidelines for writing maintainable, reliable UI tests.

## Element Finding

### Prefer Text Over Names

Text is user-visible and less likely to change arbitrarily:

```csharp
// Good - uses visible text
await Click("Settings");
await Click("Save Changes");

// Less robust - implementation detail
await Click(Search.ByName("SettingsButton_v2"));
```

### Use ByAdjacent for Forms

Form fields are best found by their labels:

```csharp
// Good - resilient to layout changes
await TextInput(Search.ByAdjacent("Email:"), "test@example.com");

// Fragile - depends on hierarchy
await TextInput(Search.ByPath("Form/Row2/EmailInput"), "test@example.com");
```

### Use ByName for Containers

Panels and containers should use ByName:

```csharp
await Wait(Search.ByName("SettingsPanel"));
await Wait(Search.ByName("LoadingScreen"));
```

## Test Structure

### One Scenario Per Test

Each test should verify one thing:

```csharp
// Good - focused tests
public class LoginWithValidCredentialsTest : UITestBehaviour { }
public class LoginWithInvalidPasswordTest : UITestBehaviour { }
public class LoginWithEmptyFieldsTest : UITestBehaviour { }

// Avoid - tests multiple scenarios
public class LoginTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Tests valid login
        // Then tests invalid login
        // Then tests empty fields
        // Hard to maintain, unclear what failed
    }
}
```

### Arrange-Act-Assert Pattern

Structure tests clearly:

```csharp
protected override async UniTask Test()
{
    // Arrange - get to starting state
    await Click("Login");

    // Act - perform the action being tested
    await TextInput(Search.ByAdjacent("Username:"), "testuser");
    await TextInput(Search.ByAdjacent("Password:"), "password");
    await Click("Submit");

    // Assert - verify the result
    await Wait(Search.ByName("Dashboard"), seconds: 10);
}
```

## Waiting

### Always Wait for UI

Never assume UI is ready immediately:

```csharp
// Good
await Click("OpenDialog");
await Wait(Search.ByName("Dialog"), seconds: 5);
await Click("Confirm");

// Bad - race condition
await Click("OpenDialog");
await Click("Confirm");
```

### Use Appropriate Timeouts

Different operations need different timeouts:

```csharp
// Fast UI transitions
await Wait(Search.ByName("Menu"), seconds: 2);

// Network operations
await Wait(Search.ByName("DataLoaded"), seconds: 30);

// Scene loads
await Wait(Search.ByName("GameplayUI"), seconds: 60);
```

### Wait for Conditions, Not Time

```csharp
// Good - waits for actual condition
await Wait(
    Search.ByText("Submit")
        .With<Button>(b => b.interactable),
    seconds: 10
);

// Bad - arbitrary fixed wait
await Wait(seconds: 2);
await Click("Submit");
```

## Maintainability

### Keep Tests Independent

Tests should not depend on other tests:

```csharp
// Good - each test sets up its own state
public class ViewProfileTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        await NavigateToProfile();  // Sets up state
        await VerifyProfileDisplayed();
    }
}

// Bad - depends on previous test
public class EditProfileTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Assumes ViewProfileTest ran first
        await Click("Edit");
    }
}
```

### Extract Common Actions

Create helper methods for repeated sequences:

```csharp
public class BaseTest : UITestBehaviour
{
    protected async UniTask Login(string user, string pass)
    {
        await Click("Login");
        await TextInput(Search.ByAdjacent("Username:"), user);
        await TextInput(Search.ByAdjacent("Password:"), pass);
        await Click("Submit");
        await Wait(Search.ByName("Dashboard"), seconds: 10);
    }

    protected async UniTask Logout()
    {
        await Click("Menu");
        await Click("Logout");
        await Wait(Search.ByName("LoginScreen"), seconds: 5);
    }
}
```

### Use Descriptive Names

```csharp
// Good - clear what's being tested
[UITest(Story = "User can add item to cart from product page")]
public class AddToCartFromProductPageTest : UITestBehaviour { }

// Bad - unclear
public class CartTest1 : UITestBehaviour { }
```

## Performance

### Don't Over-Wait

Use just enough wait time:

```csharp
// Good - reasonable timeout with early exit
await Wait(Search.ByName("Panel"), seconds: 5);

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
    Search.ByName("TutorialPopup"),
    required: false,
    timeout: 2
);
if (tutorial != null)
{
    await Click("CloseTutorial");
}
```

### Fail with Clear Messages

Let the framework's timeout messages help debugging - they include what was being searched for.

## Related Pages

- [[Creating Your First Test]]
- [[Search Queries]]
- [[Test Recording]]
