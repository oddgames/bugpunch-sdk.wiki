# Assertions

Use standard NUnit assertions with UITest's `Find`, `GetValue`, and `Search.Reflect()` to validate UI state and game values.

## UI Element Assertions

Use `Find` with NUnit assertions to validate UI state:

### Element Existence

```csharp
// Assert element exists
var button = await Find<Button>(Name("SubmitButton"), required: false);
Assert.IsNotNull(button, "Submit button should exist");

// Assert element doesn't exist
var spinner = await Find<Transform>(Name("LoadingSpinner"), required: false);
Assert.IsNull(spinner, "Loading spinner should not exist");
```

### Text Content

```csharp
// Using GetValue<string> for text
var scoreText = await GetValue<string>(Name("ScoreLabel"));
Assert.AreEqual("Score: 100", scoreText);

// Or find and check directly
var title = await Find<TMP_Text>(Name("Title"));
Assert.AreEqual("Welcome Back!", title.text);
```

### Toggle State

```csharp
// Using GetValue<bool> for toggle state
var soundEnabled = await GetValue<bool>(Name("SoundToggle"));
Assert.IsTrue(soundEnabled, "Sound should be enabled");

// Or find and check directly
var muteToggle = await Find<Toggle>(Name("MuteToggle"));
Assert.IsFalse(muteToggle.isOn, "Mute should be off");
```

### Slider Value

```csharp
// Using GetValue<float> for slider value
var volume = await GetValue<float>(Name("VolumeSlider"));
Assert.AreEqual(0.75f, volume, 0.01f);

// Or find and check directly
var progress = await Find<Slider>(Name("ProgressBar"));
Assert.AreEqual(0.5f, progress.value, 0.1f);
```

### Interactable State

```csharp
// Find and check interactable
var submitBtn = await Find<Button>(Name("SubmitButton"));
Assert.IsTrue(submitBtn.interactable, "Submit should be interactable");

var lockedBtn = await Find<Button>(Name("LockedFeature"));
Assert.IsFalse(lockedBtn.interactable, "Locked feature should be disabled");
```

## Static Path Assertions

Access game state via reflection using `Search.Reflect()`. Supports dot-separated paths to static fields, properties, and nested members. Useful when tests don't have direct assembly references.

### Search.Reflect()

Create a Search object from a static path:

```csharp
// Access static properties
var health = Search.Reflect("PlayerManager.Instance.Health").FloatValue;
var name = Search.Reflect("Player.Instance.Name").StringValue;
var isReady = Search.Reflect("GameManager.Instance.IsReady").BoolValue;

// Navigate to nested properties
var maxHealth = Search.Reflect("Player.Instance.DamageController").Property("MaxHealth").FloatValue;

// Get typed values
var score = Search.Reflect("GameManager.Instance").GetValue<int>("Score");
```

### Using NUnit Assertions

Use standard NUnit assertions with `.Value` to validate static path values:

```csharp
// Verify instance exists
Assert.IsNotNull(Search.Reflect("GameManager.Instance").Value);

// Verify boolean is true
Assert.IsTrue(Search.Reflect("GameManager.Instance.IsReady").BoolValue);

// Verify specific value
Assert.AreEqual(100, Search.Reflect("GameManager.Instance.Score").Value);

// Verify string value
Assert.AreEqual("TestPlayer", Search.Reflect("Player.Instance.Name").Value);

// Comparisons
Assert.Greater(Search.Reflect("Player.Instance.Score").Value, 0);
Assert.Less(Search.Reflect("Game.TimeRemaining").Value, 60);
```

### Value Properties

| Property | Description | Example |
|----------|-------------|---------|
| `Value` | Get raw object value | `.Value` |
| `StringValue` | Get string value | `.StringValue` |
| `BoolValue` | Get boolean value | `.BoolValue` |
| `IntValue` | Get integer value | `.IntValue` |
| `FloatValue` | Get float value | `.FloatValue` |
| `ArrayValue` | Get array as object[] | `.ArrayValue` |

### Iterating Arrays

Static paths that resolve to arrays can be iterated:

```csharp
// Iterate over items
foreach (var item in Search.Reflect("Inventory.Items"))
{
    var name = item.Property("Name").StringValue;
    var count = item.Property("Count").IntValue;
}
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
await WaitFor(Search.Reflect("GameManager.Instance.IsReady"));

// Wait for player to spawn
await WaitFor(Search.Reflect("Player.Instance"), timeout: 30f);
```

### WaitFor<T> (Static Path Value)

Wait for a static path to equal a specific value:

```csharp
// Wait for score to reach target
await WaitFor(Search.Reflect("GameManager.Instance.Score"), 100, timeout: 60f);

// Wait for health to reach value
await WaitFor(Search.Reflect("Player.Instance.Health"), 100f, timeout: 10f);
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

The `WaitFor(path)` method checks for "truthy" values:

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
var count = await GetValue<string>(Name("CartCount"));
Assert.AreEqual("1", count);
```

### Wait Then Assert

```csharp
await WaitFor(new Search().Name("LoadingComplete"));
var dashboard = await Find<Transform>(Name("Dashboard"), required: false);
Assert.IsNotNull(dashboard, "Dashboard should be visible");
var loginForm = await Find<Transform>(Name("LoginForm"), required: false);
Assert.IsNull(loginForm, "Login form should be gone");
```

### Game State Validation

```csharp
await Click("StartGame");
await WaitFor(Search.Reflect("GameManager.Instance.IsPlaying"));
Assert.Greater(Search.Reflect("Player.Instance.Health").Value, 0);
```

### Form Validation

```csharp
await TextInput(Adjacent("Email:"), "test@example.com");
var submitBtn = await Find<Button>(Name("SubmitButton"));
Assert.IsTrue(submitBtn.interactable, "Submit should be enabled after valid email");

await Click("SubmitButton");
await WaitForNot(new Search().Name("SubmitButton"));
var success = await Find<TMP_Text>(Text("Success"), required: false);
Assert.IsNotNull(success, "Success message should appear");
```

## Related Pages

- [[Wait and Find]]
- [[Test Actions]]
- [[Search Queries]]
