# Search Hierarchy Filters

Filter elements based on their position in the GameObject hierarchy.

## Overview

Hierarchy filters let you find elements based on their parent, children, ancestors, descendants, or siblings. This is useful when:
- Multiple elements have the same name but different parents
- You need to find a button inside a specific panel
- You want to find elements relative to a known element

## Filters

### HasParent

Find elements whose **immediate parent** matches a search.

```csharp
// Find buttons directly inside "Toolbar"
await Click(Type<Button>().HasParent("Toolbar"));

// Find input fields directly inside settings panel
await TextInput(Type<TMP_InputField>().HasParent(Name("SettingsPanel")), "value");
```

### HasAncestor

Find elements with **any ancestor** (parent, grandparent, etc.) matching a search.

```csharp
// Find any button anywhere under "MainMenu"
await Click(Type<Button>().HasAncestor("MainMenu"));

// Find sliders anywhere inside a scroll view
var sliders = await FindAll<Slider>(Type<Slider>().HasAncestor(Type<ScrollRect>()));
```

### HasChild

Find elements that have an **immediate child** matching a search.

```csharp
// Find panels that contain an "Icon" child
await Click(Name("*Panel*").HasChild("Icon"));

// Find buttons with a specific icon
await Click(Type<Button>().HasChild(Sprite("settings_icon")));

// Find buttons by their text label (v1.0.38+)
await Click(HasChild(Text("Submit")).Type<Button>());
```

> **Note (v1.0.38)**: `Text()` now only matches elements with text components directly attached. Use `HasChild(Text(...))` to find parent containers like buttons. See [[Search.Text]] for details.

### HasDescendant

Find elements that have **any descendant** (child, grandchild, etc.) matching a search.

```csharp
// Find scroll views containing "Load More" text anywhere
await Click(Type<ScrollRect>().HasDescendant(Text("Load More")));

// Find panels containing any button
var panels = await FindAll<RectTransform>(Name("*Panel").HasDescendant(Type<Button>()));

// Find buttons with deeply nested text (v1.0.38+)
// Button → Container → Label → Text ("Play")
await Click(HasDescendant(Text("Play")).Type<Button>());
```

### HasSibling

Find elements that have a **sibling** (same parent) matching a search.

```csharp
// Find input fields next to labels
await TextInput(Type<TMP_InputField>().HasSibling(Text("Username:")), "testuser");

// Find buttons that have a sibling icon
await Click(Type<Button>().HasSibling(Name("*Icon*")));
```

## Transform Methods

These methods change **what** is returned, not what is matched.

### GetParent / GetParent<T>

Return the **parent** of the matched element instead of the element itself.

```csharp
// Find "Icon" but return its parent
await Click(Name("Icon").GetParent());

// Find text and return its parent Button
var button = await Find<Button>(Text("Submit").GetParent<Button>());

// Find icon and get parent with ScrollRect component
var scrollRect = await Find<ScrollRect>(Sprite("item_*").GetParent<ScrollRect>());
```

### GetChild

Return a **child** of the matched element at a specific index.

```csharp
// Find "Container" but return its first child
await Click(Name("Container").GetChild(0));

// Get the second child of a panel
var secondItem = await Find<Transform>(Name("ItemList").GetChild(1));
```

### GetChild<T>

Return a child that has a specific component type.

```csharp
// Find panel and return its child Button
var button = await Find<Button>(Name("SettingsPanel").GetChild<Button>());

// Find container and get child Slider
await ClickSlider(Name("VolumeContainer").GetChild<Slider>(), 0.5f);
```

### GetSibling

Return a **sibling** of the matched element at a relative offset.

```csharp
// Find "Label" and return the next sibling (+1)
await Click(Text("Username:").GetSibling(1));

// Find element and get previous sibling (-1)
var prev = await Find<Transform>(Name("Item3").GetSibling(-1));
```

## Examples

### Finding Buttons in Specific Panels

```csharp
// Click "Submit" button only if it's in the login panel
await Click(Text("Submit").HasAncestor("LoginPanel"));

// Click any button in the toolbar
await Click(Type<Button>().HasParent("Toolbar").First());
```

### Navigating Form Fields

```csharp
// Find input field that's a sibling of "Email:" label
await TextInput(Type<TMP_InputField>().HasSibling(Text("Email:")), "test@example.com");

// Alternative: use Adjacent for form fields (recommended)
await TextInput(Adjacent("Email:"), "test@example.com");
```

### Working with Nested Structures

```csharp
// Find the scroll view that contains our target item
var scrollView = await Find<ScrollRect>(
    Type<ScrollRect>().HasDescendant(Text("Rare Item"))
);

// Find panels that have both a title and a close button
var closablePanels = await FindAll<RectTransform>(
    Name("*Panel")
        .HasChild(Name("Title"))
        .HasChild(Name("CloseButton"))
);
```

### Getting Parent Components

```csharp
// Click an icon but interact with its parent button
await Click(Sprite("play_icon").GetParent<Button>());

// Find text and get the scroll rect it's inside
var container = await Find<ScrollRect>(Text("Item *").GetParent<ScrollRect>());
```

## Chaining

Hierarchy filters can be combined with other search methods:

```csharp
// Find interactable button in settings panel, top-right region
await Click(
    Type<Button>()
        .HasAncestor("SettingsPanel")
        .Interactable()
        .InRegion(ScreenRegion.TopRight)
        .First()
);
```

## Related Pages

- [[Search Queries]]
- [[Search.Adjacent]]
- [[Search Chaining]]
- [[Search.Spatial]]
