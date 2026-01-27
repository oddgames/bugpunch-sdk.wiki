# Indexers

Access array elements, list items, and dictionary values using indexer syntax on static paths and property results.

## Overview

Indexers provide three ways to access collection elements:

1. **Index() method** - Explicit method calls
2. **C# indexer syntax** - Native `[]` operator
3. **Inline syntax** - Indexers embedded in path strings

All methods work with:
- Arrays (`string[]`, `int[]`, etc.)
- Lists (`List<T>`)
- Dictionaries (`Dictionary<TKey, TValue>`)
- Any type with an indexer property

## Index() Method

### Integer Index

Access array or list elements by position:

```csharp
// Access first item in array
var first = Search.Reflect("Inventory.Items").Index(0);
var name = first.Property("Name").StringValue;

// Access list element
var player = Search.Reflect("GameManager.Players").Index(1);
var score = player.Property("Score").IntValue;

// Chain with property navigation
var weaponDamage = Search.Reflect("Player.Inventory")
    .Property("Weapons")
    .Index(0)
    .Property("Damage")
    .IntValue;
```

### String Key

Access dictionary values by key:

```csharp
// Access dictionary value
var volume = Search.Reflect("Config.Settings").Index("volume").FloatValue;

// Access complex dictionary value
var player = Search.Reflect("PlayerManager.PlayersByName").Index("Player1");
var health = player.Property("Health").FloatValue;

// Chain dictionary access with properties
var teamScore = Search.Reflect("LeaderBoard.Teams")
    .Index("RedTeam")
    .Property("TotalScore")
    .IntValue;
```

## C# Indexer Syntax

Use native C# indexer syntax for cleaner, more readable code:

### Integer Indexing

```csharp
// Array/list access with []
var weapon = Search.Reflect("Player.Inventory").Property("Weapons")[0];
var damage = weapon.Property("Damage").IntValue;

// Equivalent to Index() method
var same = Search.Reflect("Player.Inventory").Property("Weapons").Index(0);
```

### String Indexing

```csharp
// Dictionary access with []
var value = Search.Reflect("Config.Settings")["musicVolume"].FloatValue;

// Player lookup
var player = Search.Reflect("Game.Players")["Player1"];
```

### Chained Indexers

```csharp
// 2D array access
var cell = Search.Reflect("Grid.Cells")[2][3].Property("Value").IntValue;

// Nested collections
var score = Search.Reflect("Tournament.Brackets")[0][2].Property("Score").IntValue;
```

## Inline Indexer Syntax

Include indexers directly in the path string for compact expressions:

### Array/List Index

```csharp
// Single index in path
var name = Search.Reflect("Game.Players[0].Name").StringValue;

// Multiple segments with index
var damage = Search.Reflect("Player.Inventory.Weapons[2].Damage").IntValue;
```

### Dictionary Key

Use quotes (single or double) around string keys:

```csharp
// Double quotes
var volume = Search.Reflect("Config.Settings[\"volume\"]").FloatValue;

// Single quotes (cleaner for C# strings)
var music = Search.Reflect("Config.Settings['music']").FloatValue;
```

### Chained Inline Indexers

```csharp
// 2D array
var cell = Search.Reflect("Grid.Data[1][2]").IntValue;

// Complex path with multiple indexers
var score = Search.Reflect("Game.Teams[0].Players[2].Score").IntValue;

// Mixed dictionary and array
var item = Search.Reflect("Inventory.Categories['weapons'][0].Name").StringValue;
```

## Property() with Indexers

Use indexer syntax within `.Property()` calls:

```csharp
// Access indexed property
var item = Search.Reflect("Inventory").Property("Items[0]");
var name = item.Property("Name").StringValue;

// Dictionary in Property
var setting = Search.Reflect("Config").Property("Settings[\"audio\"]");
var enabled = setting.Property("Enabled").BoolValue;

// Complex property path with indexer
var weapon = Search.Reflect("Player")
    .Property("Inventory.Weapons[0]")
    .Property("Stats.Damage")
    .IntValue;
```

## Nested Type Access

Access static fields on nested types using dot notation:

```csharp
// Dot syntax (recommended - cleaner)
var maxPlayers = Search.Reflect("GameConfig.Settings.MaxPlayers").IntValue;

// CLR nested type syntax (also works)
var same = Search.Reflect("GameConfig+Settings.MaxPlayers").IntValue;

// Combined with indexers
var defaultWeapon = Search.Reflect("PlayerDefaults.Equipment.Weapons[0]");
```

## Error Handling

### Out of Range

Throws `IndexOutOfRangeException` for invalid array/list indices:

```csharp
// Throws if array has fewer than 100 elements
var item = Search.Reflect("Items").Index(99);
```

### Missing Key

Throws `KeyNotFoundException` for missing dictionary keys:

```csharp
// Throws if key doesn't exist
var value = Search.Reflect("Settings").Index("nonexistent");
```

### Type Mismatch

Throws `InvalidOperationException` if the target doesn't support indexing:

```csharp
// Throws - strings don't support Index()
var bad = Search.Reflect("Player.Name").Index(0);
```

## Common Patterns

### Iterating with Index

```csharp
// Access multiple items by index
for (int i = 0; i < 3; i++)
{
    var player = Search.Reflect("Game.Players").Index(i);
    Debug.Log(player.Property("Name").StringValue);
}
```

### Validating Collection Contents

```csharp
// Check specific items exist and have correct values
Assert.AreEqual("Sword",
    Search.Reflect("Inventory.Weapons[0].Name").StringValue);
Assert.Greater(
    Search.Reflect("Inventory.Weapons[0].Damage").IntValue, 0);
```

### Dictionary Lookup in Tests

```csharp
// Verify player data by ID
var playerData = Search.Reflect("PlayerDB.Players")["player123"];
Assert.AreEqual("TestPlayer", playerData.Property("Name").StringValue);
Assert.AreEqual(100, playerData.Property("Score").IntValue);
```

### Nested Data Access

```csharp
// Access deeply nested game data
var bossHealth = Search.Reflect("DungeonManager.Levels[2].Rooms[5].Boss.Health").FloatValue;

// Access localization
var text = Search.Reflect("Localization.Strings['en']['welcome_message']").StringValue;
```

## Related Pages

- [[Reflection Access]] - Static path fundamentals
- [[Search Queries]] - Finding UI elements
- [[Assertions]] - Validating game state
