# Text Input

```csharp
using static ODDGames.UIAutomation.ActionExecutor;
```

Enter text into input fields using realistic keyboard simulation.

## TextInput

Type text into an input field:

```csharp
// Using adjacent label (recommended for forms)
await TextInput(Adjacent("Username:"), "testuser");
await TextInput(Adjacent("Password:"), "secret123");

// Using element name
await TextInput(Name("SearchField"), "search query");

// With submit (press Enter after typing)
await TextInput(Adjacent("Message:"), "Hello world", submit: true);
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
await TextInput(Adjacent("Email:"), "user@example.com");
await TextInput(Adjacent("Phone*"), "555-1234");
```

### By Name

When input field has a unique name:

```csharp
await TextInput(Name("UsernameInput"), "player1");
await TextInput(Name("ChatInput"), "Hello!");
```

### By Type

Find the first available input:

```csharp
await TextInput(Type<TMP_InputField>(), "test");
```

## Clearing Existing Text

The framework types into the field as-is. To clear first:

```csharp
// Find the input and clear it
var input = await Find<TMP_InputField>(Adjacent("Name:"));
input.text = "";  // Clear directly

// Then type new text
await TextInput(Adjacent("Name:"), "New Name");
```

Or use the clear-and-type pattern:

```csharp
await Click(Adjacent("Name:"));  // Focus
await PressKeys(KeyCode.LeftControl, KeyCode.A);  // Select all
await TextInput(Adjacent("Name:"), "New Name");  // Type (replaces selection)
```

## Keyboard Input

### PressKey

Press a single key:

```csharp
// By KeyCode
await PressKey(KeyCode.Escape);
await PressKey(KeyCode.Space);
await PressKey(KeyCode.Return);

// By character
await PressKey('a');
await PressKey('Z');

// By key name
await PressKey("enter");
await PressKey("space");
```

### PressKey on Element

Focus an element and press a key:

```csharp
// Focus input field and press key
await PressKey(KeyCode.Delete, Name("TextInput"));
await PressKey(KeyCode.Tab, Adjacent("Username:"));
```

### PressKeys (String)

Type a string of characters:

```csharp
// Type text character by character
await PressKeys("Hello World!");
```

This is lower-level than `TextInput` - it doesn't focus an input field first.

## Form Examples

### Login Form

```csharp
await TextInput(Adjacent("Username:"), "testuser");
await TextInput(Adjacent("Password:"), "password123");
await Click("Login");
```

### Registration Form

```csharp
await TextInput(Adjacent("First Name:"), "John");
await TextInput(Adjacent("Last Name:"), "Doe");
await TextInput(Adjacent("Email:"), "john.doe@example.com");
await TextInput(Adjacent("Password:"), "SecurePass123!");
await TextInput(Adjacent("Confirm Password:"), "SecurePass123!");
await Click("Register");
```

### Search with Submit

```csharp
// Type and press Enter
await TextInput(Name("SearchInput"), "search term", submit: true);
```

### Keyboard Shortcuts

```csharp
// Save (Ctrl+S)
await PressKey(KeyCode.LeftControl);
await PressKey(KeyCode.S);

// Copy (Ctrl+C) - note: use single key presses in sequence
await PressKey(KeyCode.LeftControl);
await PressKey(KeyCode.C);
```

### Game Controls

```csharp
// Press movement keys
await PressKey(KeyCode.W);  // Forward
await PressKey(KeyCode.Space);  // Jump
await PressKey(KeyCode.Escape);  // Pause menu
```

## Supported Components

- `UnityEngine.UI.InputField` (Legacy)
- `TMPro.TMP_InputField` (TextMeshPro)

## Related Pages

- [[Test Actions]]
- [[Search.Adjacent]]
- [[Click Actions]]
