# Wait and Find

Methods for finding UI elements and waiting for conditions.

## Setup

```csharp
using static ODDGames.UIAutomation.ActionExecutor;
```

## Find

Find a single element:

```csharp
// Find required element (throws if not found)
var button = await Find<Button>(Text("Submit"));

// Find optional element (returns null if not found)
var optional = await Find<Button>(Text("Skip"), required: false);

// Find with timeout
var delayed = await Find<Transform>(Name("LazyPanel"), timeout: 10);
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search` | Search | required | Search criteria |
| `required` | bool | `true` | Throw exception if not found |
| `timeout` | float | `10` | Seconds to wait before timeout |

## FindAll

Find all matching elements:

```csharp
// Get all buttons
var buttons = await FindAll<Button>(Type<Button>());

// Get all items with a pattern
var items = await FindAll<Transform>(Name("Item_*"));

// Count matching elements
var count = (await FindAll<Toggle>(Type<Toggle>())).Count;
```

## Wait

Wait for an element to appear:

```csharp
// Wait for element (default 10 seconds)
await Wait(Name("LoadingComplete"));

// Wait with custom timeout
await Wait(Text("Ready"), seconds: 30);

// Wait for text
await Wait("Success!");
```

### Wait Fixed Time

```csharp
// Wait fixed duration
await Wait(seconds: 2);
await Wait(seconds: 0.5f);
```

## WaitFor

Wait for a custom condition to become true:

```csharp
// Wait for custom condition
await WaitFor(() => someValue > threshold, seconds: 30, description: "value to exceed threshold");

// Wait for component state
await WaitFor(() => player.health > 0, seconds: 60, description: "player to respawn");

// Wait for scene state
await WaitFor(() => GameManager.Instance.IsReady, seconds: 30);
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `condition` | Func<bool> | required | Condition to wait for |
| `seconds` | float | `60` | Timeout in seconds |
| `description` | string | `"condition"` | Description for error message |

## SceneChange

Wait for a scene change to occur:

```csharp
// Wait for any scene change (up to 30 seconds)
await SceneChange();

// Custom timeout
await SceneChange(seconds: 60);

// With recent threshold (how recently scene must have changed)
await SceneChange(seconds: 30, recentThreshold: 1f);
```

Useful after triggering scene loads:

```csharp
await Click("Start Game");
await SceneChange(seconds: 30);
await Wait(Name("GameplayUI"));
```

## WaitFramerate

Wait for the game to reach a target framerate:

```csharp
// Wait for 30 FPS average
await WaitFramerate(averageFps: 30);

// With custom sample duration and timeout
await WaitFramerate(averageFps: 60, sampleDuration: 3f, timeout: 120f);
```

Useful for performance testing:

```csharp
// Ensure scene is loaded and running smoothly
await Wait(Name("GameplayUI"));
await WaitFramerate(30, sampleDuration: 2f, timeout: 60f);
```

### Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `averageFps` | int | required | Target average FPS |
| `sampleDuration` | float | `2` | Seconds to sample framerate |
| `timeout` | float | `60` | Max seconds to wait |

## Common Patterns

### Wait for Scene Load

```csharp
await Click("StartGame");
await SceneChange(seconds: 30);
await Wait(Name("GameplayUI"), seconds: 30);
```

### Wait for Network Response

```csharp
await Click("FetchData");
await Wait(Name("DataLoaded"), seconds: 10);
// Or wait for loading indicator to disappear
await WaitFor(() => !loadingSpinner.activeInHierarchy, seconds: 10);
```

### Wait for Animation

```csharp
await Click("OpenMenu");
await Wait(seconds: 0.5f);  // Wait for animation
await Click("MenuItem");
```

### Conditional Flow

```csharp
// Check if element exists without failing
var popup = await Find<Transform>(Name("TutorialPopup"), required: false);
if (popup != null)
{
    await Click("CloseTutorial");
}
```

### Wait for Button to Enable

```csharp
// Fill form
await TextInput(Adjacent("Email:"), "test@example.com");

// Wait for submit button to become interactable
await Wait(
    Text("Submit")
        .With<Button>(b => b.interactable),
    seconds: 5
);

await Click("Submit");
```

### Wait for List Population

```csharp
await Click("LoadItems");

// Wait for at least one item to appear
await Wait(Name("ListItem_*"), seconds: 10);

// Get all items
var items = await FindAll<Transform>(Name("ListItem_*"));
```

### Wait for Game State

```csharp
// Wait for player to be ready
await WaitFor(() => Player.Instance != null && Player.Instance.IsReady, seconds: 30);

// Wait for level to load
await WaitFor(() => LevelManager.CurrentLevel != null, seconds: 60, description: "level to load");
```

## Timeout Behavior

When an element is not found within the timeout:

- **Required elements** (`required: true`): Throws `TimeoutException`
- **Optional elements** (`required: false`): Returns `null`

```csharp
try
{
    await Find<Button>(Text("Missing"), timeout: 5);
}
catch (TimeoutException)
{
    Debug.Log("Element not found within 5 seconds");
}
```

## Polling Behavior

Find/Wait methods poll repeatedly until the element is found or timeout:

1. Execute search
2. If found, verify stability (results must be consistent for 3 consecutive frames)
3. If stable, return element
4. If not found or not yet stable, wait briefly (yield)
5. Repeat until timeout

The stability check ensures that transient or still-initializing elements are not returned prematurely. Results must match for 3 consecutive frames before they are considered stable.

## Exists

Check whether an element exists without throwing on timeout:

```csharp
// Quick existence check (returns true/false)
bool found = await Exists(Name("TutorialPopup"), timeout: 1f);

if (found)
{
    await Click("CloseTutorial");
}

// Default timeout
bool hasButton = await Exists(Text("Submit"));
```

`Exists()` is a lightweight alternative to `Find(..., required: false)` when you only need a boolean answer rather than a reference to the element.

## Related Pages

- [[Test Actions]]
- [[Search Queries]]
- [[Availability Filtering]]
