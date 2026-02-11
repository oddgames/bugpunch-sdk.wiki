# Installation

Install UIAutomation via Unity Package Manager using a git URL.

## Requirements

- Unity 2022.3 or later
- Input System Package (New Input System)
- TextMeshPro
- Custom NUnit (`com.unity.ext.nunit`) — installed automatically as a dependency

## Package Manager Installation

1. Open **Window > Package Manager**
2. Click the **+** button
3. Select **Add package from git URL...**
4. Enter:
   ```
   https://github.com/oddgames/ui-automation.git?path=package#v1.1.1
   ```
5. Click **Add**

## manifest.json Installation

Add to your `Packages/manifest.json`:

```json
{
  "dependencies": {
    "au.com.oddgames.uiautomation": "https://github.com/oddgames/ui-automation.git?path=package#v1.1.1"
  }
}
```

## Version Pinning

Pin to a specific version using git tags:

```
https://github.com/oddgames/ui-automation.git?path=package#v1.1.1
```

Or use latest (not recommended for production):

```
https://github.com/oddgames/ui-automation.git?path=package
```

## Input System Setup

UIAutomation requires the new Input System. Ensure your project is configured:

1. **Edit > Project Settings > Player**
2. Under **Other Settings > Configuration**
3. Set **Active Input Handling** to **Input System Package (New)**

If using both old and new:
- Set to **Both** (but New is recommended for UIAutomation)

## Verify Installation

After installation, verify:

1. The `ODDGames.UIAutomation` namespace is available
2. You can use the static `ActionExecutor` class
3. No compilation errors in the Console

```csharp
using System.Threading.Tasks;
using NUnit.Framework;
using UnityEngine;
using static ODDGames.UIAutomation.ActionExecutor;

[TestFixture]
public class VerifyInstallTests
{
    [Test]
    public async Task VerifyInstall()
    {
        Debug.Log("UIAutomation is installed correctly!");
        await Wait(seconds: 1);
    }
}
```

## Troubleshooting

### Missing Input System

Error: `The type or namespace 'InputSystem' does not exist`

Solution: Install Input System package:
```json
"com.unity.inputsystem": "1.7.0"
```

### Missing TextMeshPro

Error: `The type or namespace 'TMPro' could not be found`

Solution: Install TextMeshPro:
```json
"com.unity.textmeshpro": "3.0.0"
```

### Git Authentication

If you get authentication errors, ensure you have:
- Git installed and in PATH
- SSH keys configured (for SSH URLs)
- Or use HTTPS with credentials

## Next Steps

- [[Creating Your First Test]]
- [[Search Queries]]
