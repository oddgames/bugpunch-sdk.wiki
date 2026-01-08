# Text Input

Enter text into input fields using realistic keyboard simulation.

## TextInput

Type text into an input field:

```csharp
// Using adjacent label (recommended for forms)
await TextInput(Search.ByAdjacent("Username:"), "testuser");
await TextInput(Search.ByAdjacent("Password:"), "secret123");

// Using element name
await TextInput(Search.ByName("SearchField"), "search query");

// With submit (press Enter after typing)
await TextInput(Search.ByAdjacent("Message:"), "Hello world", submit: true);
```

## How It Works

1. Finds the target `InputField` or `TMP_InputField`
2. Clicks to focus the field
3. Types each character using Input System injection
4. Optionally presses Enter to submit

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `search` | Search | required | How to find the input field |
| `text` | string | required | Text to enter |
| `submit` | bool | `false` | Press Enter after typing |

## Finding Input Fields

### By Adjacent Label

Best for form fields with labels:

```csharp
await TextInput(Search.ByAdjacent("Email:"), "user@example.com");
await TextInput(Search.ByAdjacent("Phone*"), "555-1234");
```

### By Name

When input field has a unique name:

```csharp
await TextInput(Search.ByName("UsernameInput"), "player1");
await TextInput(Search.ByName("ChatInput"), "Hello!");
```

### By Type

Find the first available input:

```csharp
await TextInput(Search.ByType<TMP_InputField>(), "test");
```

## Clearing Existing Text

The framework types into the field as-is. To clear first:

```csharp
// Find the input and clear it
var input = await Find<TMP_InputField>(Search.ByAdjacent("Name:"));
input.text = "";  // Clear directly

// Then type new text
await TextInput(Search.ByAdjacent("Name:"), "New Name");
```

Or use the clear-and-type pattern:

```csharp
await Click(Search.ByAdjacent("Name:"));  // Focus
await PressKeys(KeyCode.LeftControl, KeyCode.A);  // Select all
await TextInput(Search.ByAdjacent("Name:"), "New Name");  // Type (replaces selection)
```

## Form Examples

### Login Form

```csharp
await TextInput(Search.ByAdjacent("Username:"), "testuser");
await TextInput(Search.ByAdjacent("Password:"), "password123");
await Click("Login");
```

### Registration Form

```csharp
await TextInput(Search.ByAdjacent("First Name:"), "John");
await TextInput(Search.ByAdjacent("Last Name:"), "Doe");
await TextInput(Search.ByAdjacent("Email:"), "john.doe@example.com");
await TextInput(Search.ByAdjacent("Password:"), "SecurePass123!");
await TextInput(Search.ByAdjacent("Confirm Password:"), "SecurePass123!");
await Click("Register");
```

### Search with Submit

```csharp
// Type and press Enter
await TextInput(Search.ByName("SearchInput"), "search term", submit: true);
```

## Keyboard Input

For direct key presses without input fields:

```csharp
// Single key
await PressKey(KeyCode.Escape);
await PressKey(KeyCode.Space);

// Multiple keys (chord)
await PressKeys(KeyCode.LeftControl, KeyCode.S);  // Ctrl+S
await PressKeys(KeyCode.LeftControl, KeyCode.LeftShift, KeyCode.P);  // Ctrl+Shift+P
```

## Supported Components

- `UnityEngine.UI.InputField` (Legacy)
- `TMPro.TMP_InputField` (TextMeshPro)

## Related Pages

- [[Test Actions]]
- [[Search.ByAdjacent]]
- [[Click Actions]]
