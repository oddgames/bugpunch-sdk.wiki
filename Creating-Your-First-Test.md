# Creating Your First Test

Step-by-step guide to creating and running your first UITest.

## 1. Create the Test Script

Create a new C# script in your project:

```csharp
using Cysharp.Threading.Tasks;
using ODDGames.UITest;
using UnityEngine;

[UITest(Feature = "Tutorial", Story = "First test")]
public class MyFirstTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Your test steps go here
        Debug.Log("Test started!");

        await Wait(seconds: 1);

        Debug.Log("Test completed!");
    }
}
```

## 2. Add to Scene

1. Create an empty GameObject in your scene
2. Attach your test script to it
3. The test will run automatically when Play mode starts

## 3. Run the Test

1. Enter Play mode (Ctrl+P / Cmd+P)
2. Watch the Console for test output
3. The test runs automatically

## Basic Test Example

Here's a simple test that navigates a menu:

```csharp
[UITest(Feature = "Navigation", Story = "User can access settings")]
public class NavigationTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Click the Settings button
        await Click("Settings");

        // Wait for Settings panel to appear
        await Wait(Search.ByName("SettingsPanel"), seconds: 5);

        // Click Back to return
        await Click("Back");

        // Verify we're back at main menu
        await Wait(Search.ByName("MainMenu"), seconds: 5);
    }
}
```

## Form Input Example

Test that fills out a form:

```csharp
[UITest(Feature = "Forms", Story = "User can submit contact form")]
public class FormTest : UITestBehaviour
{
    protected override async UniTask Test()
    {
        // Navigate to form
        await Click("Contact Us");

        // Fill out fields using adjacent labels
        await TextInput(Search.ByAdjacent("Name:"), "John Doe");
        await TextInput(Search.ByAdjacent("Email:"), "john@example.com");
        await TextInput(Search.ByAdjacent("Message:"), "Hello world!");

        // Submit
        await Click("Send");

        // Verify success
        await Wait(Search.ByText("Message sent!"), seconds: 10);
    }
}
```

## Test Structure Best Practices

### 1. Clear Test Names

```csharp
[UITest(Feature = "Authentication", Story = "User can log in with valid credentials")]
public class LoginWithValidCredentialsTest : UITestBehaviour { }
```

### 2. One Scenario Per Test

Keep tests focused on a single user flow:

```csharp
// Good - single focused scenario
public class AddItemToCartTest : UITestBehaviour { }
public class RemoveItemFromCartTest : UITestBehaviour { }
public class CheckoutTest : UITestBehaviour { }

// Avoid - multiple scenarios in one test
public class CartTest : UITestBehaviour { }  // Does too many things
```

### 3. Use Wait for Async UI

Always wait for UI elements before interacting:

```csharp
// Good
await Click("OpenDialog");
await Wait(Search.ByName("Dialog"), seconds: 5);
await Click("Confirm");

// Risky - dialog might not be ready
await Click("OpenDialog");
await Click("Confirm");  // May fail if dialog hasn't appeared
```

## Running Tests from Context Menu

Right-click your test script in the Inspector for options:
- **Run Test** - Run the test normally
- **Run Test (Clear Data)** - Run with PlayerPrefs cleared

## Debugging Tests

Add logging to understand test flow:

```csharp
protected override async UniTask Test()
{
    Debug.Log("Starting login test");

    await Click("Login");
    Debug.Log("Clicked login button");

    await TextInput(Search.ByAdjacent("Username:"), "testuser");
    Debug.Log("Entered username");

    // ...
}
```

## Next Steps

- [[Test Attributes]] - Add metadata to tests
- [[Search Queries]] - Learn element finding strategies
- [[Test Actions]] - All available test actions
- [[Best Practices]] - Writing maintainable tests
