# Click Actions

Methods for clicking, holding, and interacting with UI elements.

## Setup

```csharp
using NUnit.Framework;
using System.Threading.Tasks;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class ClickTests
{
    [Test]
    public async Task ClickExample()
    {
        await Click(Text("Play"));
    }
}
```

## Click

Single click on an element. Pass a `Search` — there is no implicit string conversion:

```csharp
// Click by visible text
await Click(Text("Play"));
await Click(Text("Settings"));

// Click by GameObject name
await Click(Name("SubmitButton"));
```

### Click Overloads

```csharp
// On element: waits up to searchTime (-1 = DefaultSearchTime) and clicks match number `index`
await Click(Search search, float searchTime = -1f, int index = 0);

// At a normalized screen position (0-1)
await ClickAt(float xPercent, float yPercent, bool requireReceivers = false);
await ClickAt(Vector2 normalizedPosition, bool requireReceivers = false);
```

`Click` waits for the search to match and stay stable for 3 frames, then taps the centre of the element's screen bounds. If the element is found but its centre is off-screen, the click fails rather than tapping nothing.

## ClickAt

Click at a normalized screen position:

```csharp
// Click at screen center
await ClickAt(0.5f, 0.5f);

// Click near the top-right corner
await ClickAt(0.9f, 0.9f);

// Click near the bottom-left corner
await ClickAt(0.1f, 0.1f);
```

Position parameters are fractions of the screen (0-1):
- `xPercent`: 0 = left edge, 1 = right edge
- `yPercent`: 0 = bottom edge, 1 = top edge

## DoubleClick and TripleClick

```csharp
// On element
await DoubleClick(Name("FileEntry"));
await TripleClick(Name("ParagraphText"));

// At a screen position in pixels
await DoubleClickAt(new Vector2(Screen.width / 2f, Screen.height / 2f));
await TripleClickAt(new Vector2(400, 300));
```

Note that `DoubleClickAt`, `TripleClickAt` and `HoldAt` take **pixel** coordinates, while `ClickAt` takes normalized coordinates.

## Hold

Press and hold for a duration in seconds:

```csharp
// Hold for 2 seconds
await Hold(Name("PowerButton"), 2f);

// Hold at a pixel position
await HoldAt(new Vector2(200, 200), 1.5f);
```

## Click One of Several Elements

To click whichever of several buttons is present, combine searches with `Or`:

```csharp
// Clicks whichever of "OK", "Confirm" or "Accept" is on screen
await Click(Text("OK").Or(Text("Confirm")).Or(Text("Accept")), searchTime: 5);
```

## ClickDropdown

Select dropdown options with real clicks — opens the dropdown, waits for the option list, then clicks the option. Works with `Dropdown` and `TMP_Dropdown`:

```csharp
// Select by index (0-based)
await ClickDropdown(Name("CategoryDropdown"), 1);

// Select by label text
await ClickDropdown(Name("CategoryDropdown"), "Option 2");

// Find the dropdown by its label
await ClickDropdown(Adjacent("Language:"), "English");
```

## ClickSlider

Click a slider track at a normalized position (0-1):

```csharp
// Click at 75%
await ClickSlider(Name("VolumeSlider"), 0.75f);

await ClickSlider(Adjacent("Brightness"), 0.5f);
```

To set a value without simulating a click, use `SetSlider` (see [[Drag Actions]]).

## Click Indexed Elements

When several elements match, `index` picks one (0-based, in search order):

```csharp
// Click the third "Item" button
await Click(Name("ItemButton"), index: 2);

// Or pick by screen position (top-left first): the third button on screen
await Click(Name("ItemButton").Skip(2).First());
```

## Repeat Clicks

Loop to click repeatedly:

```csharp
for (int i = 0; i < 5; i++)
    await Click(Name("IncrementButton"));
```

## Click Timeout

All search-based clicks wait for the element to appear. Customize the wait with `searchTime`:

```csharp
// Wait up to 20 seconds for the element to appear
await Click(Text("DynamicButton"), searchTime: 20);
```

Change the default for every action with `DefaultSearchTime = 5f;`.

## Conditional Clicks

Check whether an element exists before clicking:

```csharp
// Doesn't throw when the element is missing
var button = await Find<Button>(Text("Optional"), throwIfMissing: false, seconds: 2);
if (button != null)
{
    await Click(Text("Optional"));
}

// Or just ask for a bool
if (await Text("Skip Tutorial").Exists(1f))
    await Click(Text("Skip Tutorial"));
```

## Complete Examples

### Menu Navigation

```csharp
await Click(Text("Settings"));
await Click(Text("Audio"));
await ClickSlider(Name("MasterVolume"), 0.8f);
await ClickSlider(Name("MusicVolume"), 0.5f);
await Click(Text("Back"));
```

### Dialog Interaction

```csharp
await Click(Text("Delete"));
// Wait for confirmation dialog
await WaitFor(Name("ConfirmDialog"));
await Click(Text("Confirm"));
```

### Form Interaction

```csharp
await ClickDropdown(Name("Country"), "United States");
await Click(Text("I agree to the terms"));  // Toggle label
await Click(Text("Submit"));
```

### List Item Selection

```csharp
// Double-click to open
await DoubleClick(Name("Document_1"));

// Or click a specific index
await Click(Name("ListItem"), index: 2);
```

### Position-Based Clicking

```csharp
// Click center of screen
await ClickAt(0.5f, 0.5f);

// Click each quadrant
await ClickAt(0.25f, 0.75f);  // Top-left
await ClickAt(0.75f, 0.75f);  // Top-right
await ClickAt(0.25f, 0.25f);  // Bottom-left
await ClickAt(0.75f, 0.25f);  // Bottom-right
```

## Related Pages

- [[Test Actions]]
- [[Text Input]]
- [[Drag Actions]]
- [[Wait and Find]]
