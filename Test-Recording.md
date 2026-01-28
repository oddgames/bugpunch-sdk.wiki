# Test Recording

Record UI interactions to automatically generate test code.

## Overview

UITest includes a recording system that captures your interactions and generates test code. This is useful for:

- Quickly creating test scaffolding
- Capturing complex interaction sequences
- Documenting manual test flows

## Starting a Recording

### Via Editor Menu

1. **Window > Analysis > UI Automation > Create Test Recorder**
2. This creates a recorder GameObject in your scene
3. Enter Play mode
4. Interact with your UI normally
5. Stop Play mode to generate code

### Via Component

1. Add `UITestRecorder` component to any GameObject
2. Configure recording options in Inspector
3. Enter Play mode and interact

## Recording Options

| Option | Description |
|--------|-------------|
| **Auto Start** | Begin recording when Play mode starts |
| **Record Clicks** | Capture mouse/touch clicks |
| **Record Text Input** | Capture keyboard text entry |
| **Record Drags** | Capture drag operations |

## Generated Code

After recording, code is generated based on your interactions:

```csharp
using NUnit.Framework;
using System.Threading.Tasks;
using static ODDGames.UIAutomation.ActionExecutor;

[Test]
public async Task RecordedTest()
{
    await Click("PlayButton");
    await Wait(seconds: 0.5f);
    await Click("SettingsButton");
    await TextInput(Name("PlayerNameInput"), "TestPlayer");
    await Click("SaveButton");
}
```

## How Recording Works

1. **UITestInputInterceptor** captures Input System events
2. Events are logged with timestamps and target elements
3. On stop, events are analyzed and converted to test code
4. Code uses the most appropriate search method for each element

## Recording Tips

### 1. Slow Down

Move deliberately so the recorder captures each interaction clearly.

### 2. Use Meaningful Element Names

Elements with good names produce better code:

```csharp
// From well-named elements
await Click("SettingsButton");

// From poorly-named elements
await Click(Path("Canvas/Panel/Button (3)"));
```

### 3. Review Generated Code

Always review and clean up generated code:

```csharp
// Generated (verbose)
await Click("MainMenuButton");
await Wait(seconds: 0.234f);
await Click("PlayButton");
await Wait(seconds: 0.156f);

// Cleaned up
await Click("MainMenuButton");
await Click("PlayButton");
```

## AI-Assisted Generation

UITest can use AI to improve generated code:

1. **Edit > Project Settings > UITest**
2. Configure your Gemini API key
3. Select a model (gemini-2.0-flash recommended)
4. Generated code will be improved with:
   - Better wait conditions
   - Appropriate search methods
   - Cleaned up timing

## Limitations

- Recording captures interactions, not assertions
- Complex gestures may need manual adjustment
- Timing-sensitive sequences may need tuning
- Generated code is a starting point, not final

## Manual vs Recording

| Use Recording When | Write Manually When |
|--------------------|---------------------|
| Exploring new UI | You know the flow well |
| Creating initial scaffolding | Writing assertions |
| Documenting existing flows | Complex conditional logic |
| Many similar test cases | Performance-critical tests |

## Related Pages

- [[Creating Your First Test]]
- [[Test Actions]]
- [[Best Practices]]
