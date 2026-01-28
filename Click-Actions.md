# Click Actions

Methods for clicking, holding, and interacting with UI elements.

## Setup

```csharp
using NUnit.Framework;
using System.Threading.Tasks;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class ClickTests
{
    [Test]
    public async Task ClickExample()
    {
        await Click("Play");
    }
}
```

## Click

Single click on an element:

```csharp
// Click by text (most common)
await Click("Play");
await Click("Settings");

// Click by search
await Click(Name("SubmitButton"));
await Click(Text("Continue"));
```

### Click Overloads

```csharp
// On element with options
await Click(Search search, bool throwIfMissing = true, float searchTime = 10, int repeat = 0, int index = 0);

// At screen center
await Click();

// At screen position (percentages 0-1)
await ClickAt(float xPercent, float yPercent);
```

## ClickAt

Click at a specific screen position:

```csharp
// Click at screen center
await ClickAt(0.5f, 0.5f);

// Click at top-right corner
await ClickAt(0.9f, 0.9f);

// Click at bottom-left
await ClickAt(0.1f, 0.1f);
```

Position parameters use percentages (0-1):
- `xPercent`: 0 = left edge, 1 = right edge
- `yPercent`: 0 = bottom edge, 1 = top edge

## DoubleClick

Double-click an element:

```csharp
// On element
await DoubleClick("ListItem");
await DoubleClick(Name("FileEntry"));

// At screen center
await DoubleClick();

// At screen position
await DoubleClickAt(0.5f, 0.5f);
```

## Hold

Press and hold for a duration:

```csharp
// Hold for 2 seconds
await Hold("PowerButton", duration: 2f);

// Hold with search
await Hold(Name("ChargeButton"), duration: 1.5f);
```

## ClickAny

Click the first matching element from multiple searches:

```csharp
// Click whichever appears first: "OK", "Confirm", or "Accept"
await ClickAny("OK", "Confirm", "Accept");

// With options
await ClickAny(new[] { "OK", "Cancel" }, throwIfMissing: true, seconds: 5);

// Using Search
await ClickAny(Text("*Continue*"), seconds: 10);
```

## ClickDropdown

Select dropdown options using realistic clicks:

```csharp
// Select by index (0-based)
await ClickDropdown("CategoryDropdown", 1);

// Select by label text
await ClickDropdown("CategoryDropdown", "Option 2");

// With search
await ClickDropdown(Name("LanguageDropdown"), "English");
```

This opens the dropdown, waits for the list to appear, then clicks the target option.

## ClickSlider

Click a slider at a specific position:

```csharp
// Click at 75% position (0-1 range)
await ClickSlider("VolumeSlider", 0.75f);

// With search
await ClickSlider(Name("BrightnessSlider"), 0.5f);
```

## Click Indexed Elements

When multiple elements match, click by index:

```csharp
// Click the third "Item" button (0-indexed)
await Click("Item", index: 2);

// Click first matching
await Click("Option", index: 0);
```

## Repeat Clicks

Click multiple times:

```csharp
// Click 5 times
await Click("IncrementButton", repeat: 5);
```

## Click with Timeout

All click methods automatically wait for the element to be found. Customize the timeout:

```csharp
// Wait up to 10 seconds for element to appear
await Click(Text("DynamicButton"), searchTime: 10);
```

## Scroll

Scroll wheel input:

```csharp
// Scroll on element
await Scroll("ScrollView", delta: -120);  // Scroll down
await Scroll("ScrollView", delta: 120);   // Scroll up

// At screen center
await Scroll(delta: -120);

// At screen position
await ScrollAt(0.5f, 0.5f, delta: -120);
```

## Conditional Clicks

Check if element exists before clicking:

```csharp
// Check if element exists (non-required find)
var button = await Find<Button>(Text("Optional"), required: false);
if (button != null)
{
    await Click("Optional");
}
```

## Complete Examples

### Menu Navigation

```csharp
await Click("Settings");
await Click("Audio");
await ClickSlider("MasterVolume", 0.8f);
await ClickSlider("MusicVolume", 0.5f);
await Click("Back");
```

### Dialog Interaction

```csharp
await Click("Delete");
// Wait for confirmation dialog
await Wait(Name("ConfirmDialog"));
await Click("Confirm");
```

### Form Interaction

```csharp
await ClickDropdown("Country", "United States");
await Click(Text("I agree to the terms"));  // Toggle
await Click("Submit");
```

### List Item Selection

```csharp
// Double-click to open
await DoubleClick("Document_1");

// Or click specific index
await Click("ListItem", index: 2);
```

### Position-Based Clicking

```csharp
// Click center of screen
await ClickAt(0.5f, 0.5f);

// Click in grid pattern
await ClickAt(0.25f, 0.75f);  // Top-left quadrant
await ClickAt(0.75f, 0.75f);  // Top-right quadrant
await ClickAt(0.25f, 0.25f);  // Bottom-left quadrant
await ClickAt(0.75f, 0.25f);  // Bottom-right quadrant
```

## Related Pages

- [[Test Actions]]
- [[Text Input]]
- [[Drag Actions]]
- [[Wait and Find]]
