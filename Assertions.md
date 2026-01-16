# Assertions

Methods for validating UI state and game values during tests.

## UI Element Assertions

### AssertExists

Assert that an element matching the search exists:

```csharp
// Verify element exists
AssertExists(new Search().Name("SubmitButton"));

// With custom message
AssertExists(new Search().Text("Welcome"), "Welcome text should be visible");
```

### AssertNotExists

Assert that no element matching the search exists:

```csharp
// Verify element is gone
AssertNotExists(new Search().Name("LoadingSpinner"));

// With custom message
AssertNotExists(new Search().Text("Error"), "No error message should appear");
```

### AssertText

Assert that an element's text content matches:

```csharp
// Verify exact text
AssertText(new Search().Name("ScoreLabel"), "Score: 100");

// Works with TMP_Text and legacy Text
AssertText(new Search().Name("Title"), "Welcome Back!");
```

### AssertToggle

Assert that a toggle is in a specific state:

```csharp
// Verify toggle is on
AssertToggle(new Search().Name("SoundToggle"), true);

// Verify toggle is off
AssertToggle(new Search().Name("MuteToggle"), false);
```

### AssertSlider

Assert that a slider has an expected value:

```csharp
// Verify slider value (with default tolerance of 0.01)
AssertSlider(new Search().Name("VolumeSlider"), 0.75f);

// With custom tolerance
AssertSlider(new Search().Name("ProgressBar"), 0.5f, tolerance: 0.1f);
```

### AssertInteractable

Assert that a selectable element is interactable (or not):

```csharp
// Verify button is interactable
AssertInteractable(new Search().Name("SubmitButton"), true);

// Verify button is disabled
AssertInteractable(new Search().Name("LockedFeature"), false);
```

## Static Path Assertions

Access game state via reflection using dot-separated paths. Useful when tests don't have direct assembly references.

### Assert (Truthy)

Assert that a static path resolves to a "truthy" value (not null, not zero, not false, not empty):

```csharp
// Verify instance exists
Assert("GameManager.Instance");

// Verify boolean is true
Assert("GameManager.Instance.IsReady");

// Verify value is non-zero
Assert("Player.Instance.Health");
```

### Assert<T> (Equals)

Assert that a static path equals a specific value:

```csharp
// Verify specific value
Assert("GameManager.Instance.Score", 100);

// Verify string value
Assert("Player.Instance.Name", "TestPlayer");

// Verify enum value
Assert("GameManager.Instance.State", GameState.Playing);
```

### AssertGreater

Assert that a numeric value is greater than expected:

```csharp
// Verify score is positive
AssertGreater("GameManager.Instance.Score", 0);

// Verify health above threshold
AssertGreater("Player.Instance.Health", 50.0);
```

### AssertLess

Assert that a numeric value is less than expected:

```csharp
// Verify time remaining
AssertLess("GameManager.Instance.TimeRemaining", 60.0);

// Verify damage is capped
AssertLess("Player.Instance.DamageDealt", 1000);
```

## Wait Methods

Wait for conditions to become true with timeout.

### WaitFor (Element Exists)

Wait for an element to appear:

```csharp
// Wait up to 10 seconds (default)
await WaitFor(new Search().Name("LoadingComplete"));

// Custom timeout
var found = await WaitFor(new Search().Name("GameReady"), timeout: 30f);
if (!found) Debug.Log("Timed out");
```

### WaitFor (Text Match)

Wait for an element's text to match:

```csharp
// Wait for specific text
await WaitFor(new Search().Name("StatusLabel"), "Connected");

// With timeout
await WaitFor(new Search().Name("ScoreLabel"), "Score: 100", timeout: 5f);
```

### WaitFor (Toggle State)

Wait for a toggle to reach a specific state:

```csharp
// Wait for toggle to turn on
await WaitFor(new Search().Name("ReadyToggle"), true);

// Wait for toggle to turn off
await WaitFor(new Search().Name("LoadingToggle"), false, timeout: 30f);
```

### WaitForNot (Element Gone)

Wait for an element to disappear:

```csharp
// Wait for loading spinner to disappear
await WaitForNot(new Search().Name("LoadingSpinner"));

// With timeout
await WaitForNot(new Search().Name("TutorialPopup"), timeout: 5f);
```

### WaitFor (Static Path Truthy)

Wait for a static path to become truthy:

```csharp
// Wait for game manager to be ready
await WaitFor("GameManager.Instance.IsReady");

// Wait for player to spawn
await WaitFor("Player.Instance", timeout: 30f);
```

### WaitFor<T> (Static Path Value)

Wait for a static path to equal a specific value:

```csharp
// Wait for score to reach target
await WaitFor("GameManager.Instance.Score", 100, timeout: 60f);

// Wait for state change
await WaitFor("GameManager.Instance.State", GameState.Playing, timeout: 10f);
```

## Path Resolution

Static paths are resolved using reflection:

1. The first part is the type name (e.g., `GameManager`)
2. Subsequent parts are properties or fields (e.g., `Instance.Score`)
3. Both public and private members are accessible
4. Works across all loaded assemblies

```csharp
// Examples of valid paths:
"GameManager.Instance"              // Static property
"GameManager.Instance.Score"        // Instance property
"Player.Instance.health"            // Private field (lowercase)
"Application.isPlaying"             // Unity API
"Screen.width"                      // Unity API
```

## Truthy Values

The `Assert(path)` and `WaitFor(path)` methods check for "truthy" values:

| Type | Truthy | Falsy |
|------|--------|-------|
| `object` | not null | null |
| `bool` | true | false |
| `int`, `long` | != 0 | 0 |
| `float`, `double` | != 0 | 0 |
| `string` | not empty | null or "" |

## Common Patterns

### Post-Action Validation

```csharp
await Click("AddToCart");
AssertText(new Search().Name("CartCount"), "1");
```

### Wait Then Assert

```csharp
await WaitFor(new Search().Name("LoadingComplete"));
AssertExists(new Search().Name("Dashboard"));
AssertNotExists(new Search().Name("LoginForm"));
```

### Game State Validation

```csharp
await Click("StartGame");
await WaitFor("GameManager.Instance.IsPlaying");
AssertGreater("Player.Instance.Health", 0);
```

### Form Validation

```csharp
await TextInput(Search.ByAdjacent("Email:"), "test@example.com");
AssertInteractable(new Search().Name("SubmitButton"), true);

await Click("SubmitButton");
await WaitForNot(new Search().Name("SubmitButton"));
AssertExists(new Search().Text("Success"));
```

## Related Pages

- [[Wait and Find]]
- [[Test Actions]]
- [[Search Queries]]
