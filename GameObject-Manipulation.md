# GameObject Manipulation

Methods for controlling GameObjects during tests: disable/enable, freeze physics, teleport, and toggle collisions.

## Overview

All manipulation methods are available directly on `Search` objects and return **restoration tokens** that can restore the original state:

```csharp
// Via Search
new Search().Name("Player").Freeze();
Search.Static("GameManager.Instance.player").NoClip();

// Via UITestBehaviour helpers
Freeze(Name("Player"));
NoClip(Static("GameManager.Instance.player"));
```

## Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `.Disable()` | `ActiveState` | Deactivate a GameObject |
| `.Enable()` | `ActiveState` | Activate a GameObject (can find inactive) |
| `.Freeze(includeChildren)` | `FreezeState` | Zero velocity + set kinematic on Rigidbodies |
| `.Teleport(Vector3)` | `PositionState` | Move transform to world position |
| `.NoClip(includeChildren)` | `ColliderState` | Disable all colliders |
| `.Clip(includeChildren)` | `ColliderState` | Enable all colliders |

## Disable / Enable

Control GameObject active state:

```csharp
// Disable a GameObject
new Search().Name("TutorialPanel").Disable();

// Enable an inactive GameObject (Enable() can find inactive objects)
new Search().Name("TutorialPanel").Enable();

// Via Static path
Search.Static("GameManager.Instance.tutorialPanel").Disable();
```

## Freeze

Stop physics simulation on Rigidbodies:

```csharp
// Freeze a single object (includes children by default)
new Search().Name("AITruck").Freeze();

// Freeze only the root object
new Search().Name("Player").Freeze(includeChildren: false);

// Via Static path
Search.Static("GameManager.Instance.player").Freeze();
```

Freeze sets:
- `isKinematic = true`
- `linearVelocity = Vector3.zero`
- `angularVelocity = Vector3.zero`

Works with both `Rigidbody` (3D) and `Rigidbody2D` (2D).

## Teleport

Move a transform instantly to a world position:

```csharp
// Teleport to position
new Search().Name("Player").Teleport(new Vector3(100, 0, 50));

// Via Static path
Search.Static("GameManager.Instance.player").Teleport(Vector3.zero);
```

Children maintain their local positions relative to the parent.

## NoClip / Clip

Toggle collider states for pass-through or collision:

```csharp
// Disable all colliders (pass through objects)
new Search().Name("Player").NoClip();

// Enable all colliders (restore collisions)
new Search().Name("Player").Clip();

// Only affect root object, not children
new Search().Name("Player").NoClip(includeChildren: false);
```

Works with both `Collider` (3D) and `Collider2D` (2D).

## Restoration Tokens

All methods return state objects that capture the original state before modification.

### Manual Restore

```csharp
// Capture state
var state = new Search().Name("Player").NoClip();

// ... test code with colliders disabled ...

// Restore original state
state.Restore();
```

### Using Pattern (Auto-Restore)

State tokens implement `IDisposable` for automatic restoration:

```csharp
using (new Search().Name("Player").NoClip())
{
    // Colliders disabled here
    await Click(Name("Button"));
}
// Colliders automatically restored
```

### Multiple States

Stack multiple `using` blocks for complex setups:

```csharp
using (new Search().Name("AITruck").Freeze())
using (new Search().Name("Player").NoClip())
{
    // AI frozen, player has no collision
    await Teleport(Name("Player"), targetPosition);
}
// Both states restored
```

### State Properties

| Property | Description |
|----------|-------------|
| `.Count` | Number of affected components |
| `.Restore()` | Restore original state (idempotent) |

```csharp
var state = new Search().Name("Vehicle").Freeze();
Debug.Log($"Froze {state.Count} rigidbodies");
```

## UITestBehaviour Helpers

Static helper methods are available in `UITestBehaviour`:

```csharp
protected override async UniTask Test()
{
    // Helper methods
    Disable(Name("TutorialPanel"));
    Enable(Name("TutorialPanel"));
    Freeze(Name("AITruck"));
    Teleport(Name("Player"), new Vector3(100, 0, 50));
    NoClip(Name("Player"));
    Clip(Name("Player"));

    // They also return restoration tokens
    using (Freeze(Name("AITruck")))
    {
        // AI frozen
    }
}
```

## Common Patterns

### Skip Tutorial

```csharp
// Disable tutorial UI without clicking through it
Disable(Name("TutorialPanel"));
await Click(Name("StartGame"));
```

### Freeze AI During Setup

```csharp
using (Freeze(Name("EnemySpawner")))
{
    // Position player without AI interference
    Teleport(Name("Player"), spawnPoint);
    await WaitForSeconds(1);
}
// AI resumes
```

### Pass Through Obstacles

```csharp
using (NoClip(Name("Player")))
{
    // Move through walls to reach test location
    Teleport(Name("Player"), new Vector3(500, 0, 500));
}
// Collisions restored
```

### Test Setup and Teardown

```csharp
private Search.FreezeState _frozenAI;

[SetUp]
public void Setup()
{
    _frozenAI = Freeze(Name("AIManager"));
}

[TearDown]
public void TearDown()
{
    _frozenAI?.Restore();
}
```

## Error Handling

Methods throw `InvalidOperationException` if the target is not found:

```csharp
// Throws if "NonExistent" not found
new Search().Name("NonExistent").Disable();
```

Methods return zero-count states if no applicable components exist:

```csharp
// Returns FreezeState with Count = 0 if no Rigidbodies
var state = new Search().Name("StaticObject").Freeze();
Debug.Log(state.Count); // 0
```

## Related Pages

- [[Test Actions]]
- [[Reflection Access]]
- [[Search Queries]]
- [[Wait and Find]]
