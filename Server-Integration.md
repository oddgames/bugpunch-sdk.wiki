# Server Integration

UIAutomation can automatically upload test diagnostic sessions to a server for centralized viewing and analysis.

## Setup

### 1. Configure Server Connection

Go to **Edit > Project Settings > UI Automation** to configure:

| Setting | Description |
|---------|-------------|
| **Server URL** | Base URL of the test result server (e.g., `http://localhost:5000`) |
| **API Key** | Authentication key for the server |
| **Enable Auto-Upload** | Automatically upload after each test |
| **Upload Passed Tests** | Include passed tests (not just failures) |

### 2. Test Connection

Click **Test Connection** in Project Settings to verify the server URL and API key are valid.

## Auto-Upload

When auto-upload is enabled:

1. Each test session is uploaded in the background after `TearDown()`
2. Uploads are queued — they don't block test execution
3. All queued uploads are drained when the test batch finishes (`RunFinished`)
4. The server groups sessions into **test runs** (one run per batch execution)

## Manual Upload

From **Edit > Project Settings > UI Automation**:

- **Upload Latest Session** — Upload the most recent diagnostic session
- **Upload All Sessions** — Upload all local diagnostic sessions

## Programmatic Upload

```csharp
await TestReport.UploadSession(zipPath, serverUrl, apiKey);
```

## Test Runs

Test runs group multiple test sessions from a single batch execution:

- A run is created on the server when the first actual test method starts (not on suite/fixture discovery)
- Each test session is uploaded with the run ID
- `RunFinished` marks the run as complete
- Stale runs (started but never finished) are auto-timed out by the server after 30 minutes

## Server-Side Features

The web dashboard provides:

- Browse test runs with aggregated pass/fail/warn statistics
- View individual test sessions with video playback
- Interactive hierarchy viewer with element bounds overlay
- Console log timeline synced with video
- Inspector panel for hierarchy node details
- Filter by project, branch, app version, test result

## Architecture

- **Unity Client** — `ServerSettings` (EditorPrefs), `AutoUploadHook` (queue + drain), `RunBatchCallbacks` (lifecycle)
- **Server** — ASP.NET Core API with SQLite storage
- **Web Frontend** — React + Vite viewer with video playback, hierarchy tree, console panel

## See Also

- [[Test Report]] — Diagnostic data capture
- [[UIAutomationTestFixture]] — Base test class
