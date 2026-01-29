# AI Testing

Create tests using natural language prompts without writing code. AI tests are ScriptableObject assets that appear automatically in Unity's Test Runner.

## Quick Start

1. **Create an AI Test**: Click **+ AI Test** in the Test Runner toolbar, or use **Create > UITest > AI Test**
2. **Write a prompt**: Describe what the test should do in natural language
3. **Run the test**: Tests appear under **AI** in the Test Runner

## Creating AI Tests

### From Test Runner
Click the **+ AI Test** button in the Test Runner toolbar. A new `AITest` asset will be created and selected.

### From Project Window
Right-click in the Project window and select **Create > UITest > AI Test**.

### From Inspector
The AI Test inspector shows:
- **Test Runner Discovery**: Status icon and path where test will appear
- **Prompt**: Natural language description of what to test
- **Knowledge**: Additional context for the AI (optional)
- **Configuration**: Model, max actions, timeout, action delay
- **Group**: Optional test group for organization

## Writing Effective Prompts

Good prompts are specific and describe the expected outcome:

```
Navigate to the Settings menu, toggle Dark Mode on,
verify the background color changes to dark
```

```
Open the inventory, drag the health potion to the
quick slot bar, verify it appears in slot 1
```

```
Enter 'test@example.com' in the email field,
click Submit, wait for the confirmation dialog
```

## Test Runner Integration

AI tests appear in the Test Runner under:
```
AI
  └─ MyLoginTest
  └─ SettingsTest
  └─ InventoryTest
```

### Toolbar Buttons
- **↻** - Refresh test list (triggers domain reload)
- **Copy Failed** - Copy failed test logs to clipboard
- **+ AI Test** - Create new AI test asset
- **Edit** - Select the AITest asset for the selected test

## Configuration

### AITestSettings
Configure AI testing in **Project Settings > UI Automation > AI Testing**:
- **API Key**: Your Gemini API key
- **Model**: Default model to use
- **Verbose Logging**: Enable detailed debug output
- **Global Knowledge**: Context shared across all tests

### Per-Test Settings
Each AITest asset can override:
- **Model**: Use a different model for this test
- **Max Actions**: Maximum actions before timeout (default: 50)
- **Timeout**: Maximum time in seconds (default: 180)
- **Action Delay**: Delay between actions for debugging (default: 0.3s)

## Test Groups

Organize tests into groups for shared knowledge:

1. Create an **AI Test Group** asset
2. Add group-specific knowledge (e.g., "The inventory opens with 'I' key")
3. Assign tests to the group

Group knowledge is automatically included in the AI context.

## How It Works

1. **Discovery**: `AITestDiscovery` finds all AITest assets with prompts
2. **Execution**: The AI receives a screenshot and element list
3. **Actions**: AI performs UI interactions (click, type, drag, etc.)
4. **Verification**: AI calls `pass` or `fail` based on the outcome

## Troubleshooting

### Tests Not Appearing
- Ensure the AITest has a non-empty prompt
- Click **↻** (Refresh) in the Test Runner to trigger discovery
- Check Console for "[AITestDiscovery]" messages

### Tests Failing to Start
- Verify API key in Project Settings > UI Automation > AI Testing
- Check that the test project references `com.unity.test-framework`

### AI Not Finding Elements
- Add knowledge describing element locations or appearances
- Use more specific prompts with element names or text content
