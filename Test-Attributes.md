# Test Attributes

Metadata attributes for organizing and documenting tests.

## UITestAttribute

The main attribute for marking test classes:

```csharp
[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = "Valid credentials",
    Severity = Severity.Critical
)]
public class LoginTest : UITestBehaviour { }
```

## Properties

| Property | Type | Description |
|----------|------|-------------|
| `Feature` | string | High-level feature area (e.g., "Authentication", "Shopping Cart") |
| `Story` | string | User story being tested (e.g., "User can log in") |
| `Scenario` | string | Specific scenario (e.g., "Valid credentials", "Invalid password") |
| `Severity` | Severity | Test importance level |
| `Tags` | string[] | Custom tags for filtering |

## Severity Levels

```csharp
public enum Severity
{
    Blocker,    // Critical functionality, blocks release
    Critical,   // Core feature, high priority
    Major,      // Important functionality
    Minor,      // Nice-to-have
    Trivial     // Low priority
}
```

### Usage

```csharp
// Critical login functionality
[UITest(Feature = "Auth", Severity = Severity.Critical)]
public class LoginTest : UITestBehaviour { }

// Minor UI polish
[UITest(Feature = "UI", Severity = Severity.Trivial)]
public class TooltipTest : UITestBehaviour { }
```

## Feature Organization

Group tests by feature:

```csharp
// Authentication tests
[UITest(Feature = "Authentication", Story = "Login")]
public class LoginTest : UITestBehaviour { }

[UITest(Feature = "Authentication", Story = "Logout")]
public class LogoutTest : UITestBehaviour { }

[UITest(Feature = "Authentication", Story = "Password Reset")]
public class PasswordResetTest : UITestBehaviour { }

// Shopping tests
[UITest(Feature = "Shopping", Story = "Add to Cart")]
public class AddToCartTest : UITestBehaviour { }

[UITest(Feature = "Shopping", Story = "Checkout")]
public class CheckoutTest : UITestBehaviour { }
```

## Story and Scenario

Use Story for the user goal, Scenario for variations:

```csharp
[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = "Valid credentials"
)]
public class LoginValidTest : UITestBehaviour { }

[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = "Invalid password shows error"
)]
public class LoginInvalidPasswordTest : UITestBehaviour { }

[UITest(
    Feature = "Authentication",
    Story = "User can log in",
    Scenario = "Empty fields show validation"
)]
public class LoginEmptyFieldsTest : UITestBehaviour { }
```

## Tags

Add custom tags for filtering:

```csharp
[UITest(
    Feature = "Performance",
    Tags = new[] { "slow", "nightly" }
)]
public class LongRunningTest : UITestBehaviour { }

[UITest(
    Feature = "Integration",
    Tags = new[] { "network", "requires-server" }
)]
public class NetworkTest : UITestBehaviour { }
```

## Reading Attributes at Runtime

Access test metadata programmatically:

```csharp
var testComponent = GetComponent<UITestBehaviour>();
var attribute = testComponent.GetType()
    .GetCustomAttribute<UITestAttribute>();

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
[UITest(Severity = Severity.Blocker, Story = "App launches")]

// Critical - core functionality
[UITest(Severity = Severity.Critical, Story = "User can make purchase")]

// Major - important but not blocking
[UITest(Severity = Severity.Major, Story = "User can filter search results")]

// Minor - polish
[UITest(Severity = Severity.Minor, Story = "Animations play smoothly")]
```

## Related Pages

- [[Creating Your First Test]]
- [[Best Practices]]
- [[Test Actions]]
