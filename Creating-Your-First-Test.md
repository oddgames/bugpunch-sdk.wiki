# Creating Your First Test

Step-by-step guide to creating and running your first UIAutomation test.

## 1. Create the Test Script

Create a new C# script in your project's `Assets/Tests/PlayMode/` folder:

```csharp
using System.Collections;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.TestTools;
using Cysharp.Threading.Tasks;
using static ODDGames.UIAutomation.UIAutomation;

[TestFixture]
public class MyFirstTests
{
    [UnityTest]
    public IEnumerator MyFirstTest()
    {
        return UniTask.ToCoroutine(async () =>
        {
            Debug.Log("Test started!");
            await Wait(seconds: 1);
            Debug.Log("Test completed!");
        });
    }
}
```

## 2. Set Up Test Assembly

Ensure you have a test assembly definition:

1. Create `Assets/Tests/PlayMode/Tests.asmdef`
2. Configure it to reference:
   - `ODDGames.UIAutomation`
   - `UniTask`
   - `UnityEngine.TestRunner`
   - `nunit.framework`

## 3. Run the Test

1. Open **Window > General > Test Runner**
2. Select **PlayMode** tab
3. Click **Run All** or select your test and click **Run Selected**

## Basic Test Example

Here's a simple test that navigates a menu:

```csharp
[TestFixture]
public class NavigationTests
{
    [UnityTest]
    public IEnumerator UserCanAccessSettings()
    {
        return UniTask.ToCoroutine(async () =>
        {
            await EnsureSceneLoaded("MainMenuScene");

            // Click the Settings button
            await Click(Name("SettingsButton"));

            // Wait for Settings panel to appear
            await WaitFor(Name("SettingsPanel"), seconds: 5);

            // Click Back to return
            await Click(Name("BackButton"));

            // Verify we're back at main menu
            await WaitFor(Name("MainMenu"), seconds: 5);
        });
    }
}
```

## Form Input Example

Test that fills out a form:

```csharp
[TestFixture]
public class FormTests
{
    [UnityTest]
    public IEnumerator UserCanSubmitContactForm()
    {
        return UniTask.ToCoroutine(async () =>
        {
            await EnsureSceneLoaded("ContactScene");

            // Navigate to form
            await Click(Name("ContactUsButton"));

            // Fill out fields using adjacent labels
            await TextInput(Adjacent("Name:"), "John Doe");
            await TextInput(Adjacent("Email:"), "john@example.com");
            await TextInput(Adjacent("Message:"), "Hello world!");

            // Submit
            await Click(Name("SendButton"));

            // Verify success
            await WaitFor(Text("Message sent!"), seconds: 10);
        });
    }
}
```

## Test Structure Best Practices

### 1. Clear Test Names

Use descriptive names that explain the scenario:

```csharp
[UnityTest]
public IEnumerator Login_WithValidCredentials_ShowsMainMenu() { }

[UnityTest]
public IEnumerator Login_WithInvalidPassword_ShowsErrorMessage() { }
```

### 2. One Scenario Per Test

Keep tests focused on a single user flow:

```csharp
// Good - single focused scenarios
public IEnumerator AddItemToCart_IncreasesCartCount() { }
public IEnumerator RemoveItemFromCart_DecreasesCartCount() { }
public IEnumerator Checkout_WithEmptyCart_ShowsWarning() { }

// Avoid - multiple scenarios in one test
public IEnumerator CartTests() { }  // Does too many things
```

### 3. Use Wait for Async UI

Always wait for UI elements before interacting:

```csharp
// Good
await Click(Name("OpenDialogButton"));
await WaitFor(Name("Dialog"), seconds: 5);
await Click(Name("ConfirmButton"));

// Risky - dialog might not be ready
await Click(Name("OpenDialogButton"));
await Click(Name("ConfirmButton"));  // May fail if dialog hasn't appeared
```

## Setup and Teardown

Use NUnit's setup attributes for common setup:

```csharp
[TestFixture]
public class GameplayTests
{
    [SetUp]
    public void SetUp()
    {
        // Reset game state before each test
        PlayerPrefs.DeleteAll();
    }

    [TearDown]
    public void TearDown()
    {
        // Clean up after each test
    }

    [UnityTest]
    public IEnumerator SomeTest()
    {
        return UniTask.ToCoroutine(async () =>
        {
            await EnsureSceneLoaded("GameScene");
            // Test code...
        });
    }
}
```

## Debugging Tests

Add logging to understand test flow:

```csharp
[UnityTest]
public IEnumerator LoginTest()
{
    return UniTask.ToCoroutine(async () =>
    {
        Debug.Log("Starting login test");

        await Click(Name("LoginButton"));
        Debug.Log("Clicked login button");

        await TextInput(Adjacent("Username:"), "testuser");
        Debug.Log("Entered username");

        // ...
    });
}
```

## Using Async/Await Directly (Unity 6+)

In Unity 6 and later, you can use async tests directly:

```csharp
using System.Threading.Tasks;

[Test]
public async Task MyAsyncTest()
{
    await EnsureSceneLoaded("TestScene");
    await Click(Name("Button"));
    // ...
}
```

## Next Steps

- [[Search Queries]] - Learn element finding strategies
- [[Test Actions]] - All available test actions
- [[Best Practices]] - Writing maintainable tests
