# Wait and Find

Methods for finding UI elements and waiting for conditions.

## Find

Find a single element:

```csharp
// Find required element (throws if not found)
var button = await Find<Button>(Search.ByText("Submit"));

// Find optional element (returns null if not found)
var optional = await Find<Button>(Search.ByText("Skip"), required: false);

// Find with timeout
var delayed = await Find<Transform>(Search.ByName("LazyPanel"), timeout: 10);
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
var buttons = await FindAll<Button>(Search.ByType<Button>());

// Get all items with a pattern
var items = await FindAll<Transform>(Search.ByName("Item_*"));

// Count matching elements
var count = (await FindAll<Toggle>(Search.ByType<Toggle>())).Count;
```

## Wait

Wait for an element to appear:

```csharp
// Wait for element (default 10 seconds)
await Wait(Search.ByName("LoadingComplete"));

// Wait with custom timeout
await Wait(Search.ByText("Ready"), seconds: 30);

// Wait for text
await Wait("Success!");
```

### Wait Variations

```csharp
// Wait fixed time
await Wait(seconds: 2);

// Wait for condition
await Wait(Search.ByText("Submit").With<Button>(b => b.interactable), seconds: 15);

// Wait for element to have specific state
await Wait(
    Search.ByName("ProgressBar")
        .With<Slider>(s => s.value >= 1f),
    seconds: 60
);
```

## Common Patterns

### Wait for Scene Load

```csharp
await Click("StartGame");
await Wait(Search.ByName("GameplayUI"), seconds: 30);
```

### Wait for Network Response

```csharp
await Click("FetchData");
await Wait(Search.ByName("DataLoaded"), seconds: 10);
// Or wait for loading indicator to disappear
await Wait(
    Search.ByName("LoadingSpinner").IncludeInactive(),
    seconds: 10
);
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
var popup = await Find<Transform>(Search.ByName("TutorialPopup"), required: false);
if (popup != null)
{
    await Click("CloseTutorial");
}
```

### Wait for Button to Enable

```csharp
// Fill form
await TextInput(Search.ByAdjacent("Email:"), "test@example.com");

// Wait for submit button to become interactable
await Wait(
    Search.ByText("Submit")
        .With<Button>(b => b.interactable),
    seconds: 5
);

await Click("Submit");
```

### Wait for List Population

```csharp
await Click("LoadItems");

// Wait for at least one item to appear
await Wait(Search.ByName("ListItem_*"), seconds: 10);

// Get all items
var items = await FindAll<Transform>(Search.ByName("ListItem_*"));
```

## Timeout Behavior

When an element is not found within the timeout:

- **Required elements** (`required: true`): Throws `TimeoutException`
- **Optional elements** (`required: false`): Returns `null`

```csharp
try
{
    await Find<Button>(Search.ByText("Missing"), timeout: 5);
}
catch (TimeoutException)
{
    Debug.Log("Element not found within 5 seconds");
}
```

## Polling Behavior

Find/Wait methods poll repeatedly until the element is found or timeout:

1. Execute search
2. If found, return element
3. If not found, wait briefly (yield)
4. Repeat until timeout

## Related Pages

- [[Test Actions]]
- [[Search Queries]]
- [[Availability Filtering]]
