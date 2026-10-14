# Reflection Access

Read and change game state by reflection with `Reflect()` (also `Search.Reflect()`) and `Static()`. Tests don't need a reference to the game assembly — paths are plain strings resolved at run time.

```csharp
using static ODDGames.BugpunchSdk.ActionExecutor;
```

## Overview

```csharp
// Read values
var health = Reflect("Player.Instance.Health").GetValue<float>();
var score = Reflect("GameManager.Instance.Score").GetValue<int>();
var isReady = Reflect("GameManager.Instance.IsReady").GetValue<bool>();

// Unity APIs work too
var screenWidth = Reflect("Screen.width").GetValue<int>();
var isPlaying = Reflect("Application.isPlaying").GetValue<bool>();
```

There are two entry points:

| Entry point | Returns | Use for |
|-------------|---------|---------|
| `Reflect(path)` / `Search.Reflect(path)` | `Search` | Reading, navigating, indexers, `Invoke`, `Component`, `SetValue` |
| `Static(path)` | `StaticPath` | Lightweight reads: `StringValue`, `IntValue`, `FloatValue`, `BoolValue`, `GameObject`, iteration |

Both resolve the path **once, when called** — the result is a snapshot. Call `Reflect`/`Static` again to see a newer value, or use `WaitFor(path)` to wait for one (see [Waiting on Game State](#waiting-on-game-state)).

Reflection members (`Property`, `Component`, `Index`, `Invoke`, `SetValue`, `Value`, `GetValue<T>(subPath)`, `foreach`) only work on `Reflect` paths. Calling them on a UI search such as `Name("Button")` throws `InvalidOperationException`; for UI use `await Find<T>(search)` and read the component directly, or `await GetValue<T>(search)` (see [[Assertions]]).

## Path Resolution

1. The leading segments name a type — short names are matched across all loaded assemblies; use the namespace-qualified name if more than one type matches
2. The remaining segments are properties or fields, static or instance, public or private
3. A segment can carry indexers: `Items[0]`, `Settings["volume"]`, `Settings['music']`, `Grid[1][2]`
4. A segment can name a nested type: `GameConfig.Defaults.MaxPlayers`
5. A path that is just a type (`"PlayerPrefs"`) resolves to the `Type`, so `Property` and `Invoke` reach its static members

```csharp
// Valid paths
var a = Reflect("GameManager.Instance");                  // Static property
var b = Reflect("GameManager.Instance.Score");            // Instance member of the static instance
var c = Reflect("Player.Instance.health");                // Private field
var d = Reflect("MyGame.Managers.GameManager.Instance");  // Namespace-qualified
var e = Reflect("Game.Teams[0].Players[2].Score");        // Inline indexers
var f = Reflect("Config.Settings[\"volume\"]");           // Dictionary key
```

An unknown type fails the test; a missing member or a null in the middle of the path throws `InvalidOperationException`.

## Navigating

### Property

`.Property(name)` steps into one member (a property or field) of the current value:

```csharp
var maxHealth = Reflect("Player.Instance")
    .Property("DamageController")
    .Property("MaxHealth")
    .GetValue<float>();
```

`Property` takes a single member name — no dots or indexers. For a deeper hop in one call, use a dotted sub-path with `GetValue<T>`, or put it in the original path:

```csharp
var damage = Reflect("Player.Instance").GetValue<float>("Inventory.EquippedWeapon.Damage");
var damage2 = Reflect("Player.Instance.Inventory.EquippedWeapon.Damage").GetValue<float>();
```

### Indexers

`.Index(int)` for arrays, lists and integer indexers; `.Index(string)` for dictionaries and string indexers. C# indexer syntax is equivalent:

```csharp
// Array / list element
var firstItem = Reflect("Inventory.Items").Index(0);
var itemName = firstItem.Property("Name").GetValue<string>();

// Dictionary by key
var volume = Reflect("Config.Settings").Index("volume").GetValue<float>();

// Indexer syntax
var weapon = Reflect("Player.Inventory").Property("Weapons")[0];
var music = Reflect("Config.Settings")["musicVolume"].GetValue<float>();
var cell = Reflect("Grid.Cells")[2][3].Property("Value").GetValue<int>();
```

### Iterating

A path that resolves to an array or list can be iterated; each element is a `Search`:

```csharp
foreach (var truck in Reflect("TruckManager.AllTrucks"))
{
    var truckName = truck.Property("Name").GetValue<string>();
    var hp = truck.GetValue<float>("DamageController.Health");
    Debug.Log($"{truckName}: {hp} HP");
}
```

See [[Iterating Elements]] for iterating UI elements.

## Reading Values

| Member | Description |
|--------|-------------|
| `.Value` | Raw object |
| `.GetValue<T>()` | Typed value: exact type, then a cast (Unity types such as `Vector3`, `Color`, `Quaternion`), then `Convert.ChangeType` |
| `.GetValue<T>(subPath)` | Typed value of a dotted sub-path (indexers allowed) |

`GetValue<T>` throws `InvalidOperationException` if the value is null, the sub-path is missing, or the value can't be converted.

```csharp
var player = Reflect("Player.Instance");

string playerName = player.GetValue<string>("Name");
bool isAlive = player.GetValue<bool>("IsAlive");
int playerScore = player.GetValue<int>("Score");
Vector3 position = player.GetValue<Vector3>("transform.position");
Color tint = Reflect("Theme.PrimaryColor").GetValue<Color>();
string[] tags = player.Property("Tags").GetValue<string[]>();
object data = player.Property("CustomData").Value;
```

### Static() Shortcuts

`Static(path)` wraps the value with convenience accessors that don't throw — they return `null`/`0`/`false` when the value is null or not convertible (an unresolvable path still fails, as with `Reflect`):

```csharp
var title = Static("LevelManager.CurrentLevel.Name").StringValue;
var lives = Static("Player.Instance.Lives").IntValue;
var speed = Static("Player.Instance.Speed").FloatValue;
var paused = Static("GameManager.Instance.IsPaused").BoolValue;
var playerObject = Static("Player.Instance").GameObject;

foreach (var item in Static("Inventory.Items"))
    Debug.Log(item.GetValue<string>("Name"));
```

### Synchronous GetValue<T>(path)

```csharp
string currentName = GetValue<string>("Player.Instance.Name");
float currentHealth = GetValue<float>("Player.Instance.Health");
```

Note: `await GetValue<T>(search)` (with a `Search`) reads UI controls; `GetValue<T>(string)` reads a reflection path.

## Method Invocation

`.Invoke(name, args)` calls a method and returns the result as a `Search`; `.Invoke<T>` returns it typed:

```csharp
// Instance methods
Reflect("GameManager.Instance").Invoke("StartGame");
Reflect("Player.Instance").Invoke("TakeDamage", 10f);

// Static methods: the path resolves to a type
Reflect("PlayerPrefs").Invoke("DeleteAll");
Reflect("AccountAPI").Invoke("ForceInvalidateCurrentUser");

// Typed results
bool isValid = Reflect("Validator.Instance").Invoke<bool>("Validate", "input");
int total = Reflect("Calculator").Invoke<int>("Add", 5, 10);

// Chain from navigation
Reflect("Player.Instance").Property("Inventory").Invoke("AddItem", "Sword", 1);
```

### Async Methods

`.InvokeAsync` awaits a returned `Task`; `.InvokeAsync<T>` returns its result:

```csharp
await Reflect("AccountAPI").InvokeAsync("LogoutAsync");
await Reflect("GameManager.Instance").InvokeAsync("SaveAsync");

var config = await Reflect("DataLoader.Instance").InvokeAsync<string>("LoadAsync", "config.json");
```

### Method Resolution

1. **Exact match** on the argument types first
2. **Best compatible match** otherwise — assignable types and implicit numeric conversions (`int` → `long`, `float` → `double`)
3. **Optional parameters** are filled with their defaults when omitted
4. **Static vs instance** is chosen automatically: static when the path resolved to a type
5. **Private methods** are accessible

```csharp
// Overloads by argument type
Reflect("Calculator").Invoke("Add", 5, 10);        // Add(int, int)
Reflect("Calculator").Invoke("Add", 5.0f, 10.0f);  // Add(float, float)

// Optional parameters
// Given: void Configure(string name, int retries = 3, bool verbose = false)
Reflect("Server.Instance").Invoke("Configure", "main");
Reflect("Server.Instance").Invoke("Configure", "main", 5);
Reflect("Server.Instance").Invoke("Configure", "main", 5, true);
```

When nothing matches, the error lists the available signatures.

## Component Access

`.Component<T>()` / `.Component("TypeName")` gets a component from the GameObject behind a path (the value must be a `GameObject` or a `Component`):

```csharp
Reflect("GameModeDrag.Instance.competitorControllers[1]")
    .Component<Rigidbody>()
    .Property("isKinematic")
    .SetValue(true);

// By name, when the type isn't referenced by the test assembly
Reflect("Player.Instance")
    .Component("PlayerStats")
    .Property("health")
    .SetValue(100f);
```

Use `Property` when the member already holds the object (`.Property("Chassis")` where `Chassis` is a `Rigidbody` field), and `Component` when you need `GetComponent` on its GameObject.

## SetValue

`.SetValue(value)` writes the member reached by the last `.Property()`:

```csharp
Reflect("GameManager.Instance").Property("Score").SetValue(100);

Reflect("Config.Instance")
    .Property("Audio")
    .Property("MasterVolume")
    .SetValue(0.8f);
```

`SetValue` only works directly after `.Property()` on an object instance. It throws on a bare `Reflect()` result, on read-only properties and `readonly` fields, and when the value's type doesn't match. Static members can't be written this way — only members of an object instance.

## Waiting on Game State

Because `Reflect` snapshots, wait with the path-based `WaitFor` overloads, which re-resolve on every poll:

```csharp
// Until truthy (non-null, true, non-zero, non-empty)
await WaitFor("Player.Instance", timeout: 30f);
await WaitFor("GameManager.Instance.IsReady");

// Until equal
await WaitFor("Player.Score", 100, timeout: 60f);
await WaitFor("Game.State", "Playing", timeout: 10f);
```

## Using with NUnit Assertions

```csharp
Assert.IsNotNull(Reflect("GameManager.Instance").Value);
Assert.IsTrue(Reflect("GameManager.Instance.IsPlaying").GetValue<bool>());
Assert.AreEqual(100, Reflect("Player.Health").GetValue<int>());
Assert.Greater(Static("Player.Score").IntValue, 0);
Assert.AreEqual("MainLevel", Static("LevelManager.CurrentLevel.Name").StringValue);
```

## Common Patterns

### Game State Validation

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using ODDGames.BugpunchSdk;
using static ODDGames.BugpunchSdk.ActionExecutor;

[TestFixture]
public class GameStateTest
{
    [Test]
    public async Task VerifyGameState()
    {
        await Click(Text("Start Game"));

        await WaitFor("GameManager.Instance.IsPlaying");

        Assert.Greater(Reflect("Player.Health").GetValue<float>(), 0f);
        Assert.AreEqual(0, Reflect("Player.Score").GetValue<int>());

        await Click(Name("CollectCoin"));

        // Re-read: the earlier Reflect() results are snapshots
        await WaitFor(() => Static("Player.Score").IntValue > 0, seconds: 5, description: "score to increase");
    }
}
```

### Inventory Validation

```csharp
foreach (var item in Reflect("Inventory.Items"))
{
    var itemName = item.GetValue<string>("Name");
    var quantity = item.GetValue<int>("Quantity");
    Assert.Greater(quantity, 0, $"{itemName} should have positive quantity");
}

var sword = Reflect("Inventory.Instance").Property("EquippedWeapon");
Assert.AreEqual("IronSword", sword.GetValue<string>("Name"));
Assert.AreEqual(50, sword.GetValue<int>("Damage"));
```

### Settings Validation

```csharp
await Click(Text("Settings"));
await Click(Name("SoundToggle"));

Assert.IsFalse(Reflect("Settings.Instance.SoundEnabled").GetValue<bool>());

await DragSlider(Name("VolumeSlider"), 0f, 0.75f);
Assert.AreEqual(0.75f, Reflect("Settings.Instance.Volume").GetValue<float>(), 0.01f);
```

### Test Setup via Reflection

```csharp
// Put the game in a known state before driving the UI
Reflect("GameManager.Instance").Property("Coins").SetValue(1000);
Reflect("TutorialManager.Instance").Invoke("Skip");
await Click(Text("Shop"));
```

## Related Pages

- [[Assertions]]
- [[Wait and Find]]
- [[GameObject Manipulation]]
- [[Indexers]]
- [[Search Queries]]
