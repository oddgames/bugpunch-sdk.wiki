# Click Actions

Methods for clicking, holding, and interacting with UI elements.

## Click

Single click on an element:

```csharp
// Click by text (most common)
await Click("Play");
await Click("Settings");

// Click by search
await Click(Search.ByName("SubmitButton"));
await Click(Search.ByText("Continue"));
```

## DoubleClick

Double-click an element:

```csharp
await DoubleClick("ListItem");
await DoubleClick(Search.ByName("FileEntry"));
```

## Hold

Press and hold for a duration:

```csharp
// Hold for 2 seconds
await Hold("PowerButton", duration: 2f);

// Hold with search
await Hold(Search.ByName("ChargeButton"), duration: 1.5f);
```

## ClickAny

Click the first matching element from multiple searches:

```csharp
// Click whichever appears first: "OK", "Confirm", or "Accept"
await ClickAny("OK", "Confirm", "Accept");
```

## ClickDropdown

Select dropdown options using realistic clicks:

```csharp
// Select by index (0-based)
await ClickDropdown("CategoryDropdown", 1);

// Select by label text
await ClickDropdown("CategoryDropdown", "Option 2");

// With search
await ClickDropdown(Search.ByName("LanguageDropdown"), "English");
```

This opens the dropdown, waits for the list to appear, then clicks the target option.

## ClickSlider

Click a slider at a specific position:

```csharp
// Click at 75% position (0-1 range)
await ClickSlider("VolumeSlider", 0.75f);

// With search
await ClickSlider(Search.ByName("BrightnessSlider"), 0.5f);
```

## Click Indexed Elements

When multiple elements match, click by index:

```csharp
// Click the third "Item" button (0-indexed)
await Click("Item", index: 2);

// Click first matching
await Click("Option", index: 0);
```

## Click with Wait

All click methods automatically wait for the element to be found. Customize the timeout:

```csharp
// Wait up to 10 seconds for element to appear
await Click("DynamicButton", timeout: 10);
```

## Conditional Clicks

Check if element exists before clicking:

```csharp
// Check if element exists (non-required find)
var button = await Find<Button>(Search.ByText("Optional"), required: false);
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
await Wait(Search.ByName("ConfirmDialog"));
await Click("Confirm");
```

### Form Interaction

```csharp
await ClickDropdown("Country", "United States");
await Click(Search.ByText("I agree to the terms"));  // Toggle
await Click("Submit");
```

## Related Pages

- [[Test Actions]]
- [[Text Input]]
- [[Drag Actions]]
- [[Wait and Find]]
