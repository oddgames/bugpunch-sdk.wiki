# Wait and Find

Methods for finding UI elements and waiting for conditions.

## Setup

```csharp
using static ODDGames.BugpunchSdk.ActionExecutor;
```

## Find

Find a component on the first matching element. The component is looked up on the element, then its children, then its parents:

```csharp
// Required (fails the test if not found within 10s)
var button = await Find<Button>(Text("Submit"));

// Optional (returns null if not found)
var optional = await Find<Button>(Text("Skip"), throwIfMissing: false);

// Custom wait
var delayed = await Find<Transform>(Name("LazyPanel"), seconds: 20);
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search` | Search | required | Search criteria |
| `throwIfMissing` | bool | `true` | Fail the test if nothing is found; otherwise log a warning and return `null` |
| `seconds` | float | `10` | Seconds to wait |

## FindAll

Find components on every matching element:

```csharp
// All buttons
var buttons = await FindAll<Button>(Type<Button>());

// All items matching a wildcard
var items = await FindAll<Transform>(Name("Item_*"));

// Count matching elements
var count = (await FindAll<Toggle>(Type<Toggle>())).Count();
```

`FindAll` returns an empty sequence (it does not throw) when nothing matches within `seconds` (default 10).

To find a list/scroll view together with its child items, use `FindItems` — see [[Iterating Elements]].

## Search.Find and Search.Exists

A `Search` can also be resolved directly, returning the `GameObject` rather than a component:

```csharp
GameObject panel = await Name("SettingsPanel").Find(5f);         // null if not found
List<GameObject> rows = await Name("Row*").FindAll(5f);           // empty if none
bool hasPopup = await Name("TutorialPopup").Exists(1f);           // true / false
Vector2 pos = await Name("PlayButton").GetScreenPosition();       // throws TimeoutException if missing
```

`Exists()` is the lightweight way to branch on optional UI when you only need a `bool`.

## Wait

```csharp
// Fixed delay
await Wait(2f);
await Wait(0.5f);

// Wait for an element to appear (int seconds, default 10)
await Wait(Name("LoadingComplete"));
await Wait(Text("Ready"), 30);
```

## WaitFor

### Element Exists

```csharp
// Default 10 second timeout
await WaitFor(Name("LoadingComplete"));

// Custom timeout
await WaitFor(Name("GameReady"), timeout: 30f);
```

### Text Match

Waits until the element's `TMP_Text` / `Text` equals the expected string exactly:

```csharp
await WaitFor(Name("StatusLabel"), "Connected");
await WaitFor(Name("ScoreLabel"), "Score: 100", timeout: 5f);
```

### Element Gone

```csharp
await WaitForNot(Name("LoadingSpinner"));
await WaitForNot(Name("TutorialPopup"), timeout: 5f);
```

### Custom Condition

```csharp
// Wait for any condition
await WaitFor(() => Time.timeScale > 0f, seconds: 30, description: "game to unpause");

// Component state
var player = await Find<Rigidbody>(Name("Player"));
await WaitFor(() => player.linearVelocity.magnitude < 0.01f, seconds: 10, description: "player to stop");
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `condition` | Func<bool> | required | Condition to wait for |
| `seconds` | float | `60` | Timeout in seconds |
| `description` | string | `"condition"` | Shown in logs and the failure message |

### Reflection Paths

Wait on game state by static path (see [[Reflection Access]]):

```csharp
// Until the value is "truthy" (non-null, true, non-zero, non-empty)
await WaitFor("GameManager.Instance.IsReady");

// Until the value equals an expected value
await WaitFor("GameManager.Instance.Score", 100, timeout: 60f);
```

## SceneChange

Wait until the active scene's name differs from the name when the call started:

```csharp
// Up to 30 seconds (default)
await SceneChange();

// Custom timeout
await SceneChange(60);
```

Typical use after triggering a load:

```csharp
await Click(Text("Start Game"));
await SceneChange(30);
await WaitFor(Name("GameplayUI"));
```

## Frame Rate

```csharp
// Wait until 5 consecutive frames run at >= 20 FPS (does not fail on timeout)
await WaitForStableFrameRate();
await WaitForStableFrameRate(minFps: 30f, stableFrames: 10, timeout: 15f);

// Wait until a 2-second sample averages >= 30 FPS (fails on timeout)
await WaitFramerate(30);
await WaitFramerate(60, sampleDuration: 3f, timeout: 120f);
```

`WaitForStableFrameRate` is the usual "scene has finished loading" settle step; `WaitFramerate` is a performance check that fails the test if the target is never reached.

## Common Patterns

### Wait for Scene Load

```csharp
await Click(Text("StartGame"));
await SceneChange(30);
await WaitForStableFrameRate();
await WaitFor(Name("GameplayUI"), timeout: 30);
```

### Wait for Network Response

```csharp
await Click(Text("FetchData"));
await WaitFor(Name("DataLoaded"), timeout: 10);
// Or wait for the loading indicator to disappear
await WaitForNot(Name("LoadingSpinner"), timeout: 10);
```

### Conditional Flow

```csharp
// Branch on optional UI without failing
if (await Name("TutorialPopup").Exists(2f))
{
    await Click(Name("CloseTutorial"));
}
```

### Wait for Button to Enable

```csharp
await TextInput(Adjacent("Email:"), "test@example.com");

// Wait for the submit button to become interactable
await WaitFor(Text("Submit").With<Button>(b => b.interactable), timeout: 5);

await Click(Text("Submit"));
```

### Wait for List Population

```csharp
await Click(Text("LoadItems"));

// At least one item
await WaitFor(Name("ListItem_*"), timeout: 10);

// All of them
var items = await FindAll<Transform>(Name("ListItem_*"));
```

## Timeout Behavior

| Call | When nothing matches in time |
|------|------------------------------|
| `Click`, `WaitFor`, `WaitForNot`, `Find<T>` (default), other actions | Logs `FAILED` and throws `ActionExecutor.BugpunchTestFailureException` |
| `Find<T>(…, throwIfMissing: false)` | Logs a warning, returns `null` |
| `FindAll<T>`, `Search.FindAll` | Returns an empty collection |
| `Search.Find` | Returns `null` |
| `Search.Exists` | Returns `false` |
| `WaitForStableFrameRate` | Returns (logs "did not stabilize") |

```csharp
try
{
    await Find<Button>(Text("Missing"), seconds: 5);
}
catch (BugpunchTestFailureException)
{
    Debug.Log("Element not found within 5 seconds");
}
```

## Polling Behavior

Find/Wait methods poll until the element is found or the timeout elapses:

1. Run the search against the current scene
2. If enough elements match, require the result set to be identical for **3 consecutive frames**
3. Once stable, return the element
4. Otherwise wait (a frame while the scene is still being discovered, ~100 ms after that) and repeat

The stability check stops a test from grabbing an element that is mid-instantiation or about to be replaced.

## Related Pages

- [[Test Actions]]
- [[Search Queries]]
- [[Availability Filtering]]
