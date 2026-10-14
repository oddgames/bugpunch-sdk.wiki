# Assertions

Use standard NUnit assertions together with `Find`, `GetValue`, `Static()` and `Reflect()` to validate UI state and game values.

All examples assume:
```csharp
using static ODDGames.BugpunchSdk.ActionExecutor;
```

## UI Element Assertions

### Element Existence

```csharp
// Assert element exists
var button = await Find<Button>(Name("SubmitButton"), throwIfMissing: false);
Assert.IsNotNull(button, "Submit button should exist");

// Assert element doesn't exist (short wait so the test doesn't stall)
var spinner = await Find<Transform>(Name("LoadingSpinner"), throwIfMissing: false, seconds: 1);
Assert.IsNull(spinner, "Loading spinner should not exist");

// Or as a bool
Assert.IsTrue(await Name("SubmitButton").Exists(2f));
```

### Text Content

```csharp
// GetValue<string> reads TMP_Text, Text, TMP_InputField or InputField on the matched element
var scoreText = await GetValue<string>(Name("ScoreLabel"));
Assert.AreEqual("Score: 100", scoreText);

// Or find and check directly
var title = await Find<TMP_Text>(Name("Title"));
Assert.AreEqual("Welcome Back!", title.text);
```

### Toggle State

```csharp
// GetValue<bool> reads Toggle.isOn
var soundEnabled = await GetValue<bool>(Name("SoundToggle"));
Assert.IsTrue(soundEnabled, "Sound should be enabled");

// Or find and check directly
var muteToggle = await Find<Toggle>(Name("MuteToggle"));
Assert.IsFalse(muteToggle.isOn, "Mute should be off");
```

### Slider Value

```csharp
// GetValue<float> reads Slider.value or Scrollbar.value
var volume = await GetValue<float>(Name("VolumeSlider"));
Assert.AreEqual(0.75f, volume, 0.01f);

// Or find and check directly
var progress = await Find<Slider>(Name("ProgressBar"));
Assert.AreEqual(0.5f, progress.value, 0.1f);
```

### Dropdowns

```csharp
// GetValue<int> reads the selected index (also Slider.value, or a text label holding an int)
var selected = await GetValue<int>(Name("CategoryDropdown"));
Assert.AreEqual(1, selected);

// GetValue<string[]> reads the option labels
var options = await GetValue<string[]>(Name("CategoryDropdown"));
CollectionAssert.Contains(options, "Option 2");
```

### GetValue Types

| `T` | Reads |
|-----|-------|
| `string` | `TMP_Text`, `Text`, `TMP_InputField`, `InputField` text |
| `bool` | `Toggle.isOn` |
| `float` | `Slider.value`, `Scrollbar.value` |
| `int` | Slider value, dropdown index, or a text label parsed as int |
| `string[]` | Dropdown option labels |

The component must be on the matched element itself. `GetValue` throws `InvalidOperationException` if the element isn't found within `timeout` (default 10 s), lacks a suitable component, or `T` is unsupported.

### Interactable State

```csharp
var submitBtn = await Find<Button>(Name("SubmitButton"));
Assert.IsTrue(submitBtn.interactable, "Submit should be interactable");

var lockedBtn = await Find<Button>(Name("LockedFeature"));
Assert.IsFalse(lockedBtn.interactable, "Locked feature should be disabled");
```

## Game State Assertions

Read game state by a dot-separated static path: the first segment is a type name, the rest are static or instance properties/fields (public or private). Useful when the test assembly can't reference game code. See [[Reflection Access]] for the full reference.

### Static()

`Static(path)` resolves the path once and wraps the value:

```csharp
var health = Static("PlayerManager.Instance.Health").FloatValue;
var name = Static("Player.Instance.Name").StringValue;
var isReady = Static("GameManager.Instance.IsReady").BoolValue;

// Navigate further
var maxHealth = Static("Player.Instance").Property("DamageController").GetValue<float>("MaxHealth");

// Typed sub-path
var score = Static("GameManager.Instance").GetValue<int>("Score");
```

| Member | Description |
|--------|-------------|
| `Value` | Raw object |
| `StringValue` | String, or `ToString()` of the value |
| `BoolValue` | `true` only if the value is a `bool` true |
| `IntValue` / `FloatValue` | Numeric conversion, `0` if not convertible |
| `GameObject` | The value if it's a `GameObject`, or the component's GameObject |
| `Property(name)` | Navigate to a member (dotted paths allowed) |
| `GetValue<T>(subPath)` | Typed read of the value or a sub-path; `default` if missing |

### GetValue<T>(path)

Synchronous, typed read that throws `InvalidOperationException` if a value type resolves to null or can't be converted:

```csharp
int coins = GetValue<int>("GameManager.Instance.Coins");
Assert.GreaterOrEqual(coins, 100);
```

### Using NUnit Assertions

```csharp
// Instance exists
Assert.IsNotNull(Static("GameManager.Instance").Value);

// Boolean
Assert.IsTrue(Static("GameManager.Instance.IsReady").BoolValue);

// Specific value
Assert.AreEqual(100, Static("GameManager.Instance.Score").IntValue);
Assert.AreEqual("TestPlayer", Static("Player.Instance.Name").StringValue);

// Comparisons
Assert.Greater(Static("Player.Instance.Score").IntValue, 0);
Assert.Less(Static("Game.TimeRemaining").FloatValue, 60f);
```

### Iterating Collections

A path that resolves to an array or list can be iterated:

```csharp
foreach (var item in Static("Inventory.Items"))
{
    var itemName = item.GetValue<string>("Name");
    var count = item.GetValue<int>("Count");
    Assert.Greater(count, 0, itemName);
}
```

## Waiting Before Asserting

Prefer waiting for state over asserting immediately after an action. See [[Wait and Find]] for every overload.

```csharp
// Element appears / disappears
await WaitFor(Name("LoadingComplete"));
await WaitForNot(Name("LoadingSpinner"), timeout: 5f);

// Text matches
await WaitFor(Name("StatusLabel"), "Connected");

// Static path becomes truthy / equals a value
await WaitFor("GameManager.Instance.IsReady");
await WaitFor("GameManager.Instance.Score", 100, timeout: 60f);

// Anything else, e.g. a toggle turning on
var readyToggle = await Find<Toggle>(Name("ReadyToggle"));
await WaitFor(() => readyToggle.isOn, seconds: 10, description: "ReadyToggle on");
```

All waits fail the test (throw `BugpunchTestFailureException`) on timeout.

### Truthy Values

`WaitFor(path)` waits for a "truthy" value:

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
await Click(Name("AddToCart"));
await WaitFor(Name("CartCount"), "1", timeout: 5f);
```

### Wait Then Assert

```csharp
await WaitFor(Name("LoadingComplete"));
Assert.IsTrue(await Name("Dashboard").Exists(1f), "Dashboard should be visible");
Assert.IsFalse(await Name("LoginForm").Exists(0.5f), "Login form should be gone");
```

### Game State Validation

```csharp
await Click(Text("Start Game"));
await WaitFor("GameManager.Instance.IsPlaying");
Assert.Greater(Static("Player.Instance.Health").FloatValue, 0f);
```

### Form Validation

```csharp
await TextInput(Adjacent("Email:"), "test@example.com");
var submitBtn = await Find<Button>(Name("SubmitButton"));
Assert.IsTrue(submitBtn.interactable, "Submit should be enabled after valid email");

await Click(Name("SubmitButton"));
await WaitForNot(Name("SubmitButton"));
Assert.IsTrue(await Text("Success").Exists(5f), "Success message should appear");
```

## Related Pages

- [[Wait and Find]]
- [[Reflection Access]]
- [[Test Actions]]
- [[Search Queries]]
