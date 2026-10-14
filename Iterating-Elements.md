# Iterating Elements

Loop over UI elements and act on each one using `FindAll`, the `index` parameter on actions, `FindItems`, and reflection-path enumeration.

## FindAll

`FindAll<T>(search, seconds = 10)` returns an `IEnumerable<T>` of every match (empty if nothing matched in time):

```csharp
var menuItems = await FindAll<Button>(Name("MenuItem_*"));
foreach (var item in menuItems)
{
    Debug.Log($"Found: {item.name}");
}
```

`Search.FindAll()` gives you the `GameObject`s directly:

```csharp
var objects = await Name("MenuItem_*").FindAll();
Debug.Log($"{objects.Count} menu items");
```

## Acting on Each Element

Actions such as `Click`, `DoubleClick`, `Hold`, `Drag`, and `Type` take a `Search`, not a component. To act on each match, either pass an `index`, or wrap an element you already hold in a search that matches only that object.

### By Index

```csharp
var search = Type<Button>().OrderByPosition();
var count = (await FindAll<Button>(search)).Count();
for (int i = 0; i < count; i++)
{
    await Click(search, index: i);
    await Wait(0.5f);
}
```

Use a stable ordering (`OrderByPosition`, `OrderByName`, …) so the index refers to the same element each time.

### By Element

```csharp
foreach (var toggle in await FindAll<Toggle>(Type<Toggle>()))
{
    if (!toggle.isOn)
        await Click(new Search().Where(go => go == toggle.gameObject));
}

foreach (var item in await FindAll<RectTransform>(Name("Draggable_*")))
{
    await Drag(new Search().Where(go => go == item.gameObject), new Vector2(100, 0));
}
```

Both forms re-run the search, so the element must still be active and on screen when the action runs.

## FindItems (Container Iteration)

`FindItems(containerSearch, itemSearch = null)` finds a `ScrollRect`, `Vertical`/`Horizontal`/`GridLayoutGroup`, or `Dropdown`/`TMP_Dropdown` and returns its active child items in visual order. Enumerating it yields `(Container, Item)` pairs:

```csharp
// Items in a scroll view (ScrollRect.content children)
foreach (var (container, item) in await FindItems(Name("InventoryList")))
{
    Debug.Log($"{container.name}: {item.name}");
}

// Only items matching a filter
var rows = await FindItems(Name("ShopList"), Name("Row_*"));
Debug.Log($"{rows.Items.Count()} rows in {rows.ScrollRect?.name}");

// Shortcut: container by name
foreach (var (grid, cell) in await FindItems("InventoryGrid"))
{
    Debug.Log(cell.name);
}
```

Dropdown items are only listed while the dropdown is open. To pick options, use `ClickDropdown(search, index)` or `ClickDropdown(search, "Label")`.

To bring an off-screen list item into view and click it, use `ScrollToAndClick(Name("ItemList"), Text("Target Item"))`.

## Filtering During Iteration

`FindAll` returns a plain sequence, so LINQ works:

```csharp
var buttons = await FindAll<Button>(Type<Button>());
foreach (var button in buttons.Where(b => b.interactable))
{
    Debug.Log(button.name);
}

var items = (await FindAll<Button>(Name("Item_*").OrderByPosition())).ToList();
foreach (var item in items.Skip(2).Take(5))
{
    Debug.Log(item.name);
}
```

Or filter in the search itself. Conditions are re-evaluated on every run, so a search for "sliders below half" stops matching each slider once it has been raised:

```csharp
var lowSliders = Type<Slider>().With<Slider>(s => s.value < 0.5f).OrderByPosition();
var n = (await lowSliders.FindAll()).Count;
for (int i = 0; i < n; i++)
{
    await SetSlider(lowSliders, 1f);   // always the first remaining low slider
}
```

## Reading Properties During Iteration

Read component state directly from what `FindAll` returns:

```csharp
foreach (var label in await FindAll<TMP_Text>(Name("Label_*")))
{
    Debug.Log($"Text: {label.text}, Color: {label.color}");
}
```

`Property()` / `GetValue<T>()` on a `Search` work only for reflection paths, not scene searches.

## Reflection Path Iteration

A `Search.Reflect` path that resolves to an array or list is enumerable; each item is itself a `Search` you can navigate:

```csharp
foreach (var player in Search.Reflect("GameManager.Players"))
{
    var name = player.Property("Name").GetValue<string>();
    var score = player.Property("Score").GetValue<int>();
    Debug.Log($"{name}: {score}");
}

// Nested iteration
foreach (var truck in Search.Reflect("TruckManager.AllTrucks"))
{
    foreach (var wheel in truck.Property("Wheels"))
    {
        Debug.Log($"Wheel health: {wheel.Property("Health").GetValue<float>()}");
    }
}
```

Null items are skipped, and a non-collection value yields itself once. Enumerating a scene search (`foreach (var x in Name("..."))`) throws — use `FindAll` instead.

## Counting and Validation

```csharp
var cartItems = (await FindAll<Button>(Name("CartItem_*"))).ToList();
Assert.AreEqual(3, cartItems.Count, "Should have 3 cart items");

foreach (var item in cartItems)
{
    Assert.IsTrue(item.interactable, $"{item.name} should be interactable");
}
```

## Common Patterns

### Test All Menu Items

```csharp
using NUnit.Framework;
using System.Linq;
using System.Threading.Tasks;
using ODDGames.BugpunchSdk;
using static ODDGames.BugpunchSdk.ActionExecutor;

public class MenuNavigationTest
{
    [Test]
    public async Task TestAllMenuItems()
    {
        var menu = Name("Menu_*").OrderByPosition();
        var count = (await menu.FindAll()).Count;

        for (int i = 0; i < count; i++)
        {
            await Click(menu, index: i);
            await Wait(0.5f);
            await Click(Text("Back"));
        }
    }
}
```

### Verify All Slots Loaded

```csharp
await Click(Text("Open Inventory"));
await WaitFor(Name("InventoryPanel"));

var slots = Name("InventorySlot_*").OrderByPosition();
Assert.GreaterOrEqual((await slots.FindAll()).Count, 10, "Should load at least 10 slots");

for (int i = 0; i < 5; i++)
{
    await Click(slots, index: i);
    await WaitFor(Name("ItemDetails"));
    await Click(Name("CloseDetails"));
}
```

### Fill Every Input

```csharp
var inputs = Type<TMP_InputField>().OrderByPosition();
var count = (await inputs.FindAll()).Count;
for (int i = 0; i < count; i++)
{
    await Type(inputs, "test value", index: i);
}
```

## Related Pages

- [[Wait and Find]]
- [[Click Actions]]
- [[Reflection Access]]
- [[Test Actions]]
