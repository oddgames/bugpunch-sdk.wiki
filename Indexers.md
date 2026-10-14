# Indexers

Access array elements, list items, and dictionary values on `Search.Reflect` paths.

## Overview

Indexers work only on reflection paths (`Search.Reflect(...)` and the `Reflect(...)` shortcut) — calling them on a scene search throws `InvalidOperationException`. There are three equivalent styles:

1. **`Index()` method** — explicit calls
2. **C# indexer** — the `[]` operator on a `Search`
3. **Inline** — indexers inside the path string

Each step returns a new `Search` wrapping the value; read it with `GetValue<T>()` (or `.Value` for the raw object).

Supported targets:
- Arrays (single-dimension; use chained indexers for jagged arrays)
- `IList` (e.g. `List<T>`)
- `IDictionary` with string keys
- Any type with an `int` or `string` indexer property

## Index() Method

### Integer Index

```csharp
var first = Search.Reflect("Inventory.Items").Index(0);
var name = first.Property("Name").GetValue<string>();

var weaponDamage = Search.Reflect("Player.Inventory")
    .Property("Weapons")
    .Index(0)
    .Property("Damage")
    .GetValue<int>();
```

### String Key

```csharp
var volume = Search.Reflect("Config.Settings").Index("volume").GetValue<float>();

var teamScore = Search.Reflect("LeaderBoard.Teams")
    .Index("RedTeam")
    .Property("TotalScore")
    .GetValue<int>();
```

## C# Indexer Syntax

`search[i]` and `search["key"]` are the same as `Index(i)` / `Index("key")`:

```csharp
var weapon = Search.Reflect("Player.Inventory").Property("Weapons")[0];
var damage = weapon.Property("Damage").GetValue<int>();

var music = Search.Reflect("Config.Settings")["musicVolume"].GetValue<float>();

// Jagged arrays / nested lists
var cell = Search.Reflect("Grid.Cells")[2][3].Property("Value").GetValue<int>();
```

## Inline Indexer Syntax

Put indexers straight into the path. String keys take single or double quotes:

```csharp
var name = Search.Reflect("Game.Players[0].Name").GetValue<string>();
var damage = Search.Reflect("Player.Inventory.Weapons[2].Damage").GetValue<int>();

var volume = Search.Reflect("Config.Settings[\"volume\"]").GetValue<float>();
var music = Search.Reflect("Config.Settings['music']").GetValue<float>();

// Chained and mixed
var cell = Search.Reflect("Grid.Data[1][2]").GetValue<int>();
var score = Search.Reflect("Game.Teams[0].Players[2].Score").GetValue<int>();
var item = Search.Reflect("Inventory.Categories['weapons'][0].Name").GetValue<string>();
```

## Sub-Paths in GetValue

`Property(name)` takes a single member name. For a dotted path with indexers from an intermediate value, pass a sub-path to `GetValue<T>`:

```csharp
var player = Search.Reflect("Game.Instance").Property("Player");
var damage = player.GetValue<int>("Inventory.Weapons[0].Stats.Damage");
var enabled = player.GetValue<bool>("Settings[\"audio\"].Enabled");
```

## Nested Types

Reach static members of nested types with dots or CLR `+` syntax:

```csharp
var maxPlayers = Search.Reflect("GameConfig.Settings.MaxPlayers").GetValue<int>();
var same = Search.Reflect("GameConfig+Settings.MaxPlayers").GetValue<int>();

var defaultWeapon = Search.Reflect("PlayerDefaults.Equipment.Weapons[0]");
```

## Error Handling

| Situation | Exception |
|-----------|-----------|
| Index outside an array/list | `IndexOutOfRangeException` |
| Missing dictionary key | `KeyNotFoundException` |
| Target has no matching indexer (e.g. a `string`) | `InvalidOperationException` |
| Indexer used on a scene search (`Name(...)[0]`) | `InvalidOperationException` |

```csharp
var item = Search.Reflect("Items").Index(99);          // throws if fewer than 100 items
var value = Search.Reflect("Settings").Index("nope");   // throws if key missing
var bad = Search.Reflect("Player.Name").Index(0);       // throws: string has no Item indexer
```

## Common Patterns

### Validating Collection Contents

```csharp
Assert.AreEqual("Sword", Search.Reflect("Inventory.Weapons[0].Name").GetValue<string>());
Assert.Greater(Search.Reflect("Inventory.Weapons[0].Damage").GetValue<int>(), 0);
```

### Dictionary Lookup

```csharp
var playerData = Search.Reflect("PlayerDB.Players")["player123"];
Assert.AreEqual("TestPlayer", playerData.Property("Name").GetValue<string>());
Assert.AreEqual(100, playerData.Property("Score").GetValue<int>());
```

### Deep Data

```csharp
var bossHealth = Search.Reflect("DungeonManager.Levels[2].Rooms[5].Boss.Health").GetValue<float>();
var text = Search.Reflect("Localization.Strings['en']['welcome_message']").GetValue<string>();
```

## Related Pages

- [[Reflection Access]] - Static path fundamentals
- [[Iterating Elements]] - Looping over collections
- [[Assertions]] - Validating game state
