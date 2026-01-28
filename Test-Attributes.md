# Test Attributes

Metadata attributes for organizing and documenting tests.

## UITestAttribute

Optional attribute for adding metadata to test classes:

```csharp
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = 1,
    Severity = TestSeverity.Critical
)]
public class LoginTest { }
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `Feature` | string | High-level feature area (e.g., "Authentication", "Shopping Cart") |
| `Story` | string | User story being tested (e.g., "User can log in") |
| `Scenario` | int | Scenario number for organizing test variations |
| `Severity` | TestSeverity | Test importance level |
| `Tags` | string[] | Custom tags for filtering |
| `Description` | string | Detailed description of what the test validates |
| `Owner` | string | Person responsible for maintaining the test |
| `TimeoutSeconds` | int | Maximum test duration (default: 180) |
| `DataMode` | TestDataMode | How test data should be handled |

## TestSeverity Levels

```csharp
public enum TestSeverity
{
    Blocker,    // Critical functionality, blocks release
    Critical,   // Core feature, high priority
    Normal,     // Standard functionality (default)
    Minor,      // Nice-to-have
    Trivial     // Low priority
}
```

### Usage

```csharp
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

// Critical login functionality
[TestFixture]
[UITest(Feature = "Auth", Severity = TestSeverity.Critical)]
public class LoginTest { }

// Minor UI polish
[TestFixture]
[UITest(Feature = "UI", Severity = TestSeverity.Trivial)]
public class TooltipTest { }
```

## Feature Organization

Group tests by feature:

```csharp
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

// Authentication tests
[TestFixture]
[UITest(Feature = "Authentication", Story = "Login")]
public class LoginTest { }

[TestFixture]
[UITest(Feature = "Authentication", Story = "Logout")]
public class LogoutTest { }

[TestFixture]
[UITest(Feature = "Authentication", Story = "Password Reset")]
public class PasswordResetTest { }

// Shopping tests
[TestFixture]
[UITest(Feature = "Shopping", Story = "Add to Cart")]
public class AddToCartTest { }

[TestFixture]
[UITest(Feature = "Shopping", Story = "Checkout")]
public class CheckoutTest { }
```

## Story and Scenario

Use Story for the user goal, Scenario for variations:

```csharp
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = 1,
    Description = "Valid credentials"
)]
public class LoginValidTest { }

[TestFixture]
[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = 2,
    Description = "Invalid password shows error"
)]
public class LoginInvalidPasswordTest { }

[TestFixture]
[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = 3,
    Description = "Empty fields show validation"
)]
public class LoginEmptyFieldsTest { }
```

## Tags

Add custom tags for filtering:

```csharp
using NUnit.Framework;
using ODDGames.UIAutomation;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
[UITest(
    Feature = "Performance",
    Tags = new[] { "slow", "nightly" }
)]
public class LongRunningTest { }

[TestFixture]
[UITest(
    Feature = "Integration",
    Tags = new[] { "network", "requires-server" }
)]
public class NetworkTest { }
```

## Reading Attributes at Runtime

Access test metadata programmatically:

```csharp
var testType = typeof(LoginTest);
var attribute = testType.GetCustomAttribute<UITestAttribute>();

if (attribute != null)
{
    Debug.Log($"Feature: {attribute.Feature}");
    Debug.Log($"Story: {attribute.Story}");
    Debug.Log($"Severity: {attribute.Severity}");
}
```

## Best Practices

### 1. Consistent Feature Names

```csharp
// Good - consistent naming
[UITest(Feature = "User Profile")]
[UITest(Feature = "User Profile")]

// Avoid - inconsistent
[UITest(Feature = "User Profile")]
[UITest(Feature = "UserProfile")]
[UITest(Feature = "Profile")]
```

### 2. Descriptive Stories

```csharp
// Good - describes user goal
[UITest(Story = "User can update profile picture")]

// Avoid - too technical
[UITest(Story = "ProfileImageUploader test")]
```

### 3. Appropriate Severity

```csharp
// Blocker - app unusable without this
[UITest(Severity = TestSeverity.Blocker, Story = "App launches")]

// Critical - core functionality
[UITest(Severity = TestSeverity.Critical, Story = "User can make purchase")]

// Normal - standard functionality
[UITest(Severity = TestSeverity.Normal, Story = "User can filter search results")]

// Minor - polish
[UITest(Severity = TestSeverity.Minor, Story = "Animations play smoothly")]
```

## Related Pages

- [[Creating Your First Test]]
- [[Best Practices]]
- [[Test Actions]]
