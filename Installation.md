# Installation

Install UIAutomation via Unity Package Manager using a git URL.

## Requirements

- Unity 2022.3 or later
- Input System Package (New Input System)
- TextMeshPro
- UniTask

## Package Manager Installation

1. Open **Window > Package Manager**
2. Click the **+** button
3. Select **Add package from git URL...**
4. Enter:
   ```
   https://github.com/oddgames/ui-automation.git?path=package#v1.1.0
   ```
5. Click **Add**

## manifest.json Installation

Add to your `Packages/manifest.json`:

```json
{
  "dependencies": {
    "au.com.oddgames.uiautomation": "https://github.com/oddgames/ui-automation.git?path=package#v1.1.0"
  }
}
```

## Version Pinning

Pin to a specific version using git tags:

```
https://github.com/oddgames/ui-automation.git?path=package#v1.1.0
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
2. You can use the static `UIAutomation` class
3. No compilation errors in the Console

```csharp
using System.Collections;
using NUnit.Framework;
using UnityEngine;
using UnityEngine.TestTools;
using Cysharp.Threading.Tasks;
using static ODDGames.UIAutomation.UIAutomation;

[TestFixture]
public class VerifyInstallTests
{
    [UnityTest]
    public IEnumerator VerifyInstall()
    {
        return UniTask.ToCoroutine(async () =>
        {
            Debug.Log("UIAutomation is installed correctly!");
            await Wait(seconds: 1);
        });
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

### Missing UniTask

Error: `The type or namespace 'UniTask' could not be found`

Solution: Install UniTask via git URL:
```json
"com.cysharp.unitask": "https://github.com/Cysharp/UniTask.git?path=src/UniTask/Assets/Plugins/UniTask"
```

### Git Authentication

If you get authentication errors, ensure you have:
- Git installed and in PATH
- SSH keys configured (for SSH URLs)
- Or use HTTPS with credentials

## Next Steps

- [[Creating Your First Test]]
- [[Search Queries]]
