# Search Hierarchy Filters

Filter elements based on their position in the GameObject hierarchy.

## Overview

Hierarchy filters match elements by their parent, children, ancestors, descendants, or siblings. Use them when:
- Multiple elements share a name but live under different parents
- You need a button inside a specific panel
- You want a container identified by what it holds (e.g. a button by its label)

Every filter takes either a `Search` or a string. A string is shorthand for `Name(...)`, so `HasParent("Toolbar")` means `HasParent(Name("Toolbar"))`.

## Filters

### HasParent

The **immediate parent** matches.

```csharp
await Click(Type<Button>().HasParent("Toolbar"));
await TextInput(Type<TMP_InputField>().HasParent(Name("SettingsPanel")), "value");
```

### HasAncestor

**Any ancestor** (parent, grandparent, …) matches.

```csharp
await Click(Type<Button>().HasAncestor("MainMenu"));
var sliders = await FindAll<Slider>(Type<Slider>().HasAncestor(Type<ScrollRect>()));
```

### HasChild

An **immediate child** matches.

```csharp
await Click(Name("*Panel*").HasChild("Icon"));
await Click(Type<Button>().HasChild(Texture("settings_icon")));

// Button by its text label
await Click(Type<Button>().HasChild(Text("Submit")));
```

`Text()` only matches the object that carries the text component, so `HasChild(Text(...))` / `HasDescendant(Text(...))` is how you find the button that owns a label. See [[Search.Text]].

### HasDescendant

**Any descendant** (child, grandchild, …) matches.

```csharp
await Click(Type<ScrollRect>().HasDescendant(Text("Load More")));
var panels = await FindAll<RectTransform>(Name("*Panel").HasDescendant(Type<Button>()));

// Button → Container → Label ("Play")
await Click(Type<Button>().HasDescendant(Text("Play")));
```

### HasSibling

Another child of the **same parent** matches.

```csharp
await TextInput(Type<TMP_InputField>().HasSibling(Text("Username:")), "testuser");
await Click(Type<Button>().HasSibling(Name("*Icon*")));
```

### GetParent&lt;T&gt; / GetChild&lt;T&gt;

Despite the names, these are **filters**, not navigation: they keep elements that have a component `T` somewhere above (`GetParent<T>`) or below (`GetChild<T>`) them, excluding the element itself. The optional predicate tests that component.

```csharp
// Buttons inside any ScrollRect
var listButtons = await FindAll<Button>(Type<Button>().GetParent<ScrollRect>());

// Buttons inside a vertical ScrollRect
var verticalButtons = await FindAll<Button>(Type<Button>().GetParent<ScrollRect>(sr => sr.vertical));

// Panels that contain an interactable Button somewhere below
var panels2 = await FindAll<RectTransform>(Name("*Panel*").GetChild<Button>(b => b.interactable));
```

## Navigation Methods

These change **what is returned**, not what is matched. They run after matching and ordering, and drop results that have no such relative.

### GetParent

Return the parent of each match.

```csharp
// Find the "Icon" but click its parent
await Click(Name("Icon").GetParent());
```

### GetChild(index)

Return the child at `index` of each match.

```csharp
await Click(Name("Container").GetChild(0));
var secondItem = await Find<Transform>(Name("ItemList").GetChild(1));
```

### GetSibling(offset)

Return the sibling at a relative offset (`+1` next, `-1` previous).

```csharp
// The object right after the "Username:" label
await Click(Text("Username:").GetSibling(1));

var prev = await Find<Transform>(Name("Item3").GetSibling(-1));
```

## Examples

### Buttons in Specific Panels

```csharp
await Click(Type<Button>().HasChild(Text("Submit")).HasAncestor("LoginPanel"));
await Click(Type<Button>().HasParent("Toolbar").First());
```

### Form Fields

```csharp
// Input that's a sibling of the "Email:" label
await TextInput(Type<TMP_InputField>().HasSibling(Text("Email:")), "test@example.com");

// Usually simpler: Adjacent
await TextInput(Adjacent("Email:"), "test@example.com");
```

### Nested Structures

```csharp
var scrollView = await Find<ScrollRect>(
    Type<ScrollRect>().HasDescendant(Text("Rare Item"))
);

// Panels with both a title and a close button
var closablePanels = await FindAll<RectTransform>(
    Name("*Panel")
        .HasChild(Name("Title"))
        .HasChild(Name("CloseButton"))
);
```

### Getting Components Above a Match

`Find<T>` already falls back to the matched object's children and then parents, so you can match the icon or label and ask for the owning component:

```csharp
var playButton = await Find<Button>(Texture("play_icon"));
var container = await Find<ScrollRect>(Text("Item *").GetParent<ScrollRect>());
```

## Chaining

```csharp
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
