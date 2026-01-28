# Reflection Access

Access game state via reflection using `Search.Reflect()`. This allows tests to validate internal game state without direct assembly references, making it useful when tests are in a separate assembly from the game code.

## Overview

Static paths provide a way to access any static field, property, or nested member in your codebase:

```csharp
// Access static properties
var health = Search.Reflect("Player.Instance.Health").FloatValue;
var score = Search.Reflect("GameManager.Instance.Score").IntValue;
var isReady = Search.Reflect("GameManager.Instance.IsReady").BoolValue;

// Access Unity APIs
var screenWidth = Search.Reflect("Screen.width").IntValue;
var isPlaying = Search.Reflect("Application.isPlaying").BoolValue;
```

## Creating Static Paths

### Search.Reflect()

Create a Search object from a dot-separated path:

```csharp
// Simple static property
var instance = Search.Reflect("GameManager.Instance");

// Nested property access
var playerHealth = Search.Reflect("GameManager.Instance.Player.Health");

// Works with any static type
var timeScale = Search.Reflect("Time.timeScale");
```

### Property Navigation

Chain `.Property()` to navigate deeper into objects. You can use either chained calls or dot notation within a single call:

```csharp
// Navigate to nested properties (chained)
var damageController = Search.Reflect("Player.Instance").Property("DamageController");
var maxHealth = damageController.Property("MaxHealth").FloatValue;

// Multiple levels of navigation (chained)
var weaponDamage = Search.Reflect("Player.Instance")
    .Property("Inventory")
    .Property("EquippedWeapon")
    .Property("Damage")
    .FloatValue;

// Dot notation in Property() - equivalent to chained calls
var weaponDamage2 = Search.Reflect("Player.Instance")
    .Property("Inventory.EquippedWeapon.Damage")
    .FloatValue;

// Useful when property path is dynamic or from configuration
string propertyPath = "loadedLevel.player.racingLine";
var value = Search.Reflect("GameModeDrag.Instance").Property(propertyPath).Value;
```

## Property on UI Element Searches

`.Property()` also works on normal `Text()`, `Name()`, and `Type()` searches to access component properties via reflection. The search finds the first matching element, then `.Property()` accesses its properties:

```csharp
// Access properties on found UI elements (finds first match)
var buttonText = new Search().Name("SubmitButton").Property("interactable").BoolValue;
var sliderValue = new Search().Name("VolumeSlider").Property("value").FloatValue;

// Access nested component properties
var tmpColor = new Search().Name("Title").Property("color").Value;

// Access any property on any component
var rectWidth = new Search().Name("Panel").Property("rect").Property("width").FloatValue;

// Combine with other search methods to narrow down which element
var specificButton = new Search().Name("Submit*").Type<Button>().Property("interactable").BoolValue;
```

This is useful when you need to check a property that isn't exposed through `GetValue<T>`. Note that the search will grab the first matching entry, so use additional search criteria to ensure you get the right element.

## Value Properties

Get typed values from static paths:

| Property | Type | Description |
|----------|------|-------------|
| `Value` | object | Raw object value |
| `StringValue` | string | String value |
| `BoolValue` | bool | Boolean value |
| `IntValue` | int | Integer value |
| `FloatValue` | float | Float value |
| `Vector3Value` | Vector3 | Vector3 from static path or transform position |
| `Vector2Value` | Vector2 | Vector2 from static path or RectTransform position |
| `ColorValue` | Color | Color from static path or Image/Text color |
| `QuaternionValue` | Quaternion | Quaternion from static path or transform rotation |
| `ArrayValue` | object[] | Array as object[] |

```csharp
var path = Search.Reflect("Player.Instance");

// String
string name = path.Property("Name").StringValue;

// Boolean
bool isAlive = path.Property("IsAlive").BoolValue;

// Integer
int score = path.Property("Score").IntValue;

// Float
float health = path.Property("Health").FloatValue;

// Raw object
object data = path.Property("CustomData").Value;
```

### Unity Type Values

Access Unity types directly from static paths or UI elements:

```csharp
// Vector3 from static path
var position = Search.Reflect("Player.Instance.Transform.position").Vector3Value;

// Vector2 from UI element (gets RectTransform.anchoredPosition)
var uiPos = new Search().Name("Button").Vector2Value;

// Color from static path
var color = Search.Reflect("Theme.PrimaryColor").ColorValue;

// Color from UI element (gets Image or Text color)
var btnColor = new Search().Name("SubmitButton").ColorValue;

// Quaternion from static path
var rotation = Search.Reflect("Player.Instance.Transform.rotation").QuaternionValue;

// Quaternion from UI element (gets transform rotation)
var uiRotation = new Search().Name("RotatedPanel").QuaternionValue;
```

## GetValue<T>

Get strongly-typed values with automatic conversion:

```csharp
// From Search.Reflect()
var truck = Search.Reflect("TestTrucks.PlayerTruck");
string name = truck.GetValue<string>("Name");
float health = truck.GetValue<float>("Health");
int count = truck.GetValue<int>("Count");

// For arrays
string[] tags = truck.Property("Tags").GetValue<string[]>();
int[] scores = truck.Property("Scores").GetValue<int[]>();

// Direct static path access via ActionExecutor
string playerName = ActionExecutor.GetValue<string>("Player.Instance.Name");
float playerHealth = ActionExecutor.GetValue<float>("Player.Instance.Health");
```

## Method Invocation

Call methods on objects via reflection using `.Invoke()`:

```csharp
// Call methods on static instances
Search.Reflect("GameManager.Instance").Invoke("StartGame");
Search.Reflect("Player.Instance").Invoke("TakeDamage", 10f);

// Get return values with Invoke<T>
bool isValid = Search.Reflect("Validator.Instance").Invoke<bool>("Validate", inputData);
string result = Search.Reflect("Calculator.Instance").Invoke<string>("Calculate", 5, 10);

// Call methods on UI elements (finds first match)
new Search().Name("DialogBox").Invoke("Close");
new Search().Name("AudioManager").Invoke("PlaySound", "click");

// Chain with Property navigation
Search.Reflect("Player.Instance")
    .Property("Inventory")
    .Invoke("AddItem", "Sword", 1);

// Get return value from UI element method
int count = new Search().Name("Counter").Invoke<int>("GetCount");
```

### Method Resolution

Methods are resolved using reflection:

1. **Signature Matching**: First attempts to match method by argument types
2. **Name Fallback**: Falls back to matching by name only if signature fails
3. **Private Access**: Both public and private methods are accessible
4. **Component Search**: For UI elements, searches all components for the method

```csharp
// Works with private methods
Search.Reflect("GameManager.Instance").Invoke("InternalReset");

// Works with overloaded methods (matches by argument types)
Search.Reflect("Calculator").Invoke("Add", 5, 10);      // Add(int, int)
Search.Reflect("Calculator").Invoke("Add", 5.0f, 10.0f); // Add(float, float)
```

## Indexer Access

Access array elements, list items, and dictionary values using indexers:

### Index() Method

Use `.Index(int)` for arrays/lists or `.Index(string)` for dictionaries:

```csharp
// Access array element
var firstItem = Search.Reflect("Inventory.Items").Index(0);
var itemName = firstItem.Property("Name").StringValue;

// Access list element
var secondPlayer = Search.Reflect("GameManager.Players").Index(1);
var score = secondPlayer.Property("Score").IntValue;

// Access dictionary by key
var settings = Search.Reflect("Config.Settings").Index("volume").FloatValue;
var player = Search.Reflect("PlayerManager.PlayersByName").Index("Player1");
```

### C# Indexer Syntax

Use native C# indexer syntax for cleaner code:

```csharp
// Array/list access with []
var weapon = Search.Reflect("Player.Inventory").Property("Weapons")[0];
var damage = weapon.Property("Damage").IntValue;

// Dictionary access with []
var value = Search.Reflect("Config.Settings")["musicVolume"].FloatValue;

// Chain multiple indexers
var cell = Search.Reflect("Grid.Cells")[2][3].Property("Value").IntValue;
```

### Inline Indexer Syntax

Include indexers directly in the path string:

```csharp
// Array index in path
var name = Search.Reflect("Game.Players[0].Name").StringValue;

// Dictionary key in path (use quotes)
var setting = Search.Reflect("Config.Settings[\"volume\"]").FloatValue;

// Single quotes also work
var value = Search.Reflect("Config.Settings['music']").FloatValue;

// Chained indexers
var cell = Search.Reflect("Grid.Data[1][2]").IntValue;

// Combined with property navigation
var score = Search.Reflect("Game.Teams[0].Players[2].Score").IntValue;
```

### Property() with Indexers

Use indexer syntax within `.Property()` calls:

```csharp
// Access indexed property
var item = Search.Reflect("Inventory").Property("Items[0]");

// Dictionary access in Property
var setting = Search.Reflect("Config").Property("Settings[\"audio\"]");
```

### Nested Type Syntax

Access nested types using dot notation (in addition to the CLR `+` syntax):

```csharp
// These are equivalent:
Search.Reflect("GameConfig.Settings.MaxPlayers")     // Dot syntax (cleaner)
Search.Reflect("GameConfig+Settings.MaxPlayers")    // CLR nested type syntax

// Access static fields on nested types
var defaultHealth = Search.Reflect("PlayerStats.Defaults.Health").FloatValue;
```

## Array Iteration

Static paths that resolve to arrays can be iterated:

```csharp
// Iterate over array items
foreach (var truck in Search.Reflect("TruckManager.AllTrucks"))
{
    var name = truck.Property("Name").StringValue;
    var health = truck.Property("Health").FloatValue;
    Debug.Log($"{name}: {health} HP");
}

// Access nested properties during iteration
foreach (var player in Search.Reflect("GameManager.Players"))
{
    var weaponDamage = player.Property("Weapon").Property("Damage").FloatValue;
}
```

## Path Resolution

Static paths are resolved using reflection:

1. **Type Resolution**: The first part identifies the type (e.g., `GameManager`)
2. **Member Access**: Subsequent parts are properties or fields (e.g., `Instance.Score`)
3. **Private Access**: Both public and private members are accessible
4. **Cross-Assembly**: Works across all loaded assemblies

```csharp
// Examples of valid paths:
"GameManager.Instance"              // Static property
"GameManager.Instance.Score"        // Instance property on static instance
"Player.Instance.health"            // Private field (lowercase convention)
"Application.isPlaying"             // Unity API
"Screen.width"                      // Unity property
"MyNamespace.MyClass.StaticField"   // Fully qualified type name
```

### Type Name Resolution

Short type names are auto-resolved if unique across all assemblies:

```csharp
// Short name (works if GameManager is unique)
Search.Reflect("GameManager.Instance")

// Fully qualified (required if multiple GameManager types exist)
Search.Reflect("MyGame.Managers.GameManager.Instance")
```

## Using with NUnit Assertions

Combine static paths with NUnit for game state validation:

```csharp
// Verify instance exists
Assert.IsNotNull(Search.Reflect("GameManager.Instance").Value);

// Verify boolean state
Assert.IsTrue(Search.Reflect("GameManager.Instance.IsPlaying").BoolValue);

// Verify numeric values
Assert.AreEqual(100, Search.Reflect("Player.Health").IntValue);
Assert.Greater(Search.Reflect("Player.Score").IntValue, 0);
Assert.Less(Search.Reflect("Game.TimeRemaining").FloatValue, 60f);

// Verify string values
Assert.AreEqual("MainLevel", Search.Reflect("LevelManager.CurrentLevel.Name").StringValue);
```

## WaitFor with Static Paths

Wait for game state conditions:

```csharp
// Wait for instance to exist
await WaitFor(Search.Reflect("Player.Instance"), timeout: 30f);

// Wait for boolean to become true
await WaitFor(Search.Reflect("GameManager.Instance.IsReady"));

// Wait for specific value
await WaitFor(Search.Reflect("Player.Score"), 100, timeout: 60f);
await WaitFor(Search.Reflect("Game.State"), "Playing", timeout: 10f);
```

### Truthy Values

`WaitFor(path)` checks for "truthy" values:

| Type | Truthy | Falsy |
|------|--------|-------|
| `object` | not null | null |
| `bool` | true | false |
| `int`, `long` | != 0 | 0 |
| `float`, `double` | != 0 | 0 |
| `string` | not empty | null or "" |

## Component Access

Get a component from a GameObject and access its properties via reflection using `.Component<T>()` or `.Component(string)`:

```csharp
// Get Rigidbody component and set isKinematic
Search.Reflect("GameModeDrag.Instance.competitorControllers[1]")
    .Component<Rigidbody>()
    .Property("isKinematic")
    .SetValue(true);

// String-based version (useful when type isn't available at compile time)
Search.Reflect("Player.Instance")
    .Component("Rigidbody")
    .Property("velocity")
    .SetValue(Vector3.zero);

// From UI element searches
new Search().Name("CarController")
    .Component<Rigidbody>()
    .Property("isKinematic")
    .SetValue(true);

// Access custom component properties
new Search().Name("Player")
    .Component("PlayerStats")
    .Property("health")
    .SetValue(100f);
```

### Component vs Property

- **Component<T>()** / **Component(string)**: Gets a Unity component from a GameObject. Use when you need to access a component that exists on the object.
- **Property()**: Navigates to a property or field on the current object. Use when you have a reference and want to access its members.

```csharp
// If Chassis IS a Rigidbody property on the controller:
Search.Reflect("GameModeDrag.Instance.competitorControllers[1]")
    .Property("Chassis")           // Chassis is a Rigidbody
    .Property("isKinematic")       // Access Rigidbody properties
    .SetValue(true);

// If you need to get a component from the controller's GameObject:
Search.Reflect("GameModeDrag.Instance.competitorControllers[1]")
    .Component<Rigidbody>()        // GetComponent<Rigidbody>()
    .Property("isKinematic")
    .SetValue(true);
```

## Creating Instances

Create new instances of types for test data using `Search.New()`:

```csharp
// Create from JSON with generic type
var player = Search.New<PlayerData>(@"{ ""Name"": ""Test"", ""Health"": 100 }");
var data = player.Value as PlayerData;

// Create from JSON by type name (no generic needed)
var player2 = Search.New("PlayerData", @"{ ""Name"": ""Test"", ""Health"": 100 }");

// Create empty instance and set properties
var empty = Search.New("PlayerData");
empty.Property("Name").SetValue("Test");
empty.Property("Health").SetValue(100f);

// Use with SetValue to assign to game state
var newData = Search.New("PlayerData", @"{ ""Name"": ""TestPlayer"" }");
Search.Reflect("GameManager.Instance").Property("PlayerData").SetValue(newData.Value);
```

## JSON Serialization

Serialize and deserialize values to/from JSON using `Serialize()` and `Deserialize()` (uses Newtonsoft.Json):

### Serialize()

Serialize the current value to a JSON string:

```csharp
// Get JSON of current state
var json = Search.Reflect("Player.Instance").Property("Stats").Serialize();

// Get formatted/indented JSON
var prettyJson = Search.Reflect("Config.Instance").Property("Settings").Serialize(indented: true);

// Useful for debugging
Debug.Log(Search.Reflect("GameManager.Instance").Property("PlayerData").Serialize(true));

// Save state for later restoration
var savedState = Search.Reflect("LevelManager.Instance").Property("LevelData").Serialize();
```

### Deserialize()

Deserialize JSON and set it as the property value. The JSON is automatically deserialized to match the property's type:

```csharp
// Set a complex object from JSON
Search.Reflect("GameManager.Instance")
    .Property("PlayerData")
    .Deserialize(@"{ ""Name"": ""TestPlayer"", ""Score"": 100, ""Health"": 100.0 }");

// Set an array from JSON
Search.Reflect("Config.Instance")
    .Property("Waypoints")
    .Deserialize(@"[{""x"":0,""y"":1,""z"":0},{""x"":10,""y"":1,""z"":5}]");

// Restore previously saved state
Search.Reflect("LevelManager.Instance")
    .Property("LevelData")
    .Deserialize(savedState);

// Set test data for a test scenario
Search.Reflect("Inventory.Instance")
    .Property("Items")
    .Deserialize(@"[
        { ""Id"": ""sword"", ""Count"": 1 },
        { ""Id"": ""potion"", ""Count"": 5 }
    ]");
```

### Common Use Cases

```csharp
// Test setup - initialize game state from JSON
[SetUp]
public void SetUp()
{
    Search.Reflect("GameManager.Instance")
        .Property("PlayerData")
        .Deserialize(@"{ ""Name"": ""Test"", ""Level"": 1, ""XP"": 0 }");
}

// Snapshot and restore pattern
var originalState = Search.Reflect("Config.Instance").Property("Settings").Serialize();
try
{
    // Modify settings for test
    Search.Reflect("Config.Instance").Property("Settings")
        .Deserialize(@"{ ""Difficulty"": ""Hard"", ""Volume"": 0 }");

    // Run test...
}
finally
{
    // Restore original settings
    Search.Reflect("Config.Instance").Property("Settings").Deserialize(originalState);
}
```

## SetValue

Set property or field values via reflection using `.SetValue()`:

```csharp
// Set property via Property() chain
Search.Reflect("GameManager.Instance")
    .Property("Score")
    .SetValue(100);

// Set on component accessed via Component()
Search.Reflect("Player.Instance")
    .Component<Rigidbody>()
    .Property("isKinematic")
    .SetValue(true);

// Set on UI element property
new Search().Name("VolumeSlider")
    .Property("value")
    .SetValue(0.5f);

// Chain multiple Property() calls then SetValue
Search.Reflect("Config.Instance")
    .Property("Audio")
    .Property("MasterVolume")
    .SetValue(0.8f);
```

**Note**: `SetValue()` only works on properties accessed via `.Property()`. It won't work directly on `Search.Reflect()` results.

## Common Patterns

### Game State Validation

```csharp
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class GameStateTest
{
    [Test]
    public async Task VerifyGameState()
    {
        // Start game
        await Click("StartGame");

        // Wait for game to initialize
        await WaitFor(Search.Reflect("GameManager.Instance.IsPlaying"));

        // Verify initial state
        Assert.Greater(Search.Reflect("Player.Health").FloatValue, 0);
        Assert.AreEqual(0, Search.Reflect("Player.Score").IntValue);

        // Perform game actions
        await Click("CollectCoin");

        // Verify score increased
        Assert.Greater(Search.Reflect("Player.Score").IntValue, 0);
    }
}
```

### Inventory Validation

```csharp
// Check inventory contents
foreach (var item in Search.Reflect("Inventory.Items"))
{
    var itemName = item.Property("Name").StringValue;
    var quantity = item.Property("Quantity").IntValue;
    Assert.Greater(quantity, 0, $"{itemName} should have positive quantity");
}

// Check specific item
var sword = Search.Reflect("Inventory.Instance")
    .Property("EquippedWeapon");
Assert.AreEqual("IronSword", sword.Property("Name").StringValue);
Assert.AreEqual(50, sword.Property("Damage").IntValue);
```

### Settings Validation

```csharp
// Verify settings persistence
await Click("Settings");
await Click(Name("SoundToggle")); // Toggle sound off

// Check game state updated
Assert.IsFalse(Search.Reflect("Settings.Instance.SoundEnabled").BoolValue);

// Verify slider value
await DragSlider(Name("VolumeSlider"), 0f, 0.75f);
Assert.AreEqual(0.75f, Search.Reflect("Settings.Instance.Volume").FloatValue, 0.01f);
```

## Related Pages

- [[Assertions]]
- [[Wait and Find]]
- [[Search Queries]]
- [[Test Actions]]
