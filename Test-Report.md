# Test Report (Diagnostics)

> **Availability (v0.8.227):** the diagnostic session recorder, `TestReport`, is `internal` to the SDK. It is started by the SDK's own test fixture, which is not part of the package, and consumer test assemblies can't start a session. Your tests still get full action logging in the console (below), `Screenshot()`, and NUnit's normal results — but no session zip, video or auto-upload. This page describes what a session contains for when it is exposed.

## What You Get Today

### Action Logging

Every action logs to the Unity console as it runs, whether or not a session is active:

- `START` when an action begins
- `COMPLETE` with the result (e.g. the element that was clicked)
- `WARN` for soft failures (e.g. `Find<T>(…, throwIfMissing: false)` that found nothing)
- `FAILED` — logged with `Debug.LogError` — followed by `BugpunchTestFailureException`

Set `ActionExecutor.DebugMode = true` for more verbose search logging and slower action pacing.

### Screenshots

```csharp
// Saved to Application.persistentDataPath; returns the full path
string path = await Screenshot("after_login");
string auto = await Screenshot(); // screenshot_<utc timestamp>.png
```

### Snapshot

```csharp
await Snapshot();             // Full depth
await Snapshot(maxDepth: 3);  // Limited depth
```

`Snapshot()` records a detailed hierarchy snapshot into the active diagnostic session. With no session (the consumer case today) it logs a `WARN: no active diagnostic session` and does nothing else.

## Diagnostic Sessions

When a session is active (the SDK's internal fixture starts one in `SetUp` and ends it in `TearDown`), it captures:

| Data | Description |
|------|-------------|
| `recording.mp4` | Video of the test (1280x720, 15 FPS) |
| `video_timestamps.csv` | `frameIndex,sessionTime` per rendered frame, for video/log sync |
| `screenshot_*.png` | Screenshots at action and failure points |
| `hierarchy_*.json` | Scene hierarchy with screen-space bounds |
| `session.json` | Timeline of actions and logs, plus metadata |
| `log.txt` | Plain-text console output |
| `persistent_data/` | `Application.persistentDataPath` contents, on failure (optional) |

Sessions are packed into zips under `Application.temporaryCachePath/UIAutomation_Diagnostics/`.

### session.json

- **events** — action timeline: type, message, timestamp, hierarchy/screenshot references, caller file and line
- **logs** — all console output plus action events (log types below)
- **metadata** — Git/Plastic branch and commit, app version, platform, machine name, resolution
- **videoDuration**, **videoStartOffset**, **videoTimestampsFile** — for syncing video to the timeline (`videoTime = sessionTime - videoStartOffset`)

### Log Types

| Value | Type | Description |
|-------|------|-------------|
| 0 | Error | `Debug.LogError` |
| 1 | Assert | `Debug.LogAssertion` |
| 2 | Warning | `Debug.LogWarning` |
| 3 | Log | `Debug.Log` |
| 4 | Exception | `Debug.LogException` |
| 5 | Screenshot | Screenshot capture event |
| 6 | Snapshot | Hierarchy snapshot event |
| 7 | ActionStart | Action started |
| 8 | ActionSuccess | Action completed |
| 9 | ActionWarn | Action warning |
| 10 | ActionFailure | Action failed |

### Hierarchy Snapshots

Each snapshot records every GameObject with name, active state, path and instance ID; screen-space bounds for UI and projected bounds for 3D renderers; depth ordering; the camera view-projection matrix; and component annotations (Button, Toggle, Slider, Text, Image, …). Detailed snapshots from `Snapshot()` also record property values such as text, colors, font sizes and interactable state.

### Persistent Data Capture

On failure, `Application.persistentDataPath` (up to 3 directory levels, 50 MB total) is added to the zip. Toggle it in **Edit > Project Settings > UI Automation > Capture Persistent Data on Failure**.

## See Also

- [[Server Integration]] — uploading sessions to a server
- [[UIAutomationTestFixture]] — test base class and why it isn't shipped
- [[Test Actions]] — actions that generate diagnostic events
