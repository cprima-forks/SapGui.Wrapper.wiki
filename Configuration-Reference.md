# Configuration Reference

This page catalogs every method parameter in SapGui.Wrapper that controls **timing, behaviour, or logging**.
The library has no configuration objects or config files — all settings are passed as method parameters with sensible defaults.

Each parameter is tagged:

| Tag | Meaning |
|-----|---------|
| `[CONFIG-CANDIDATE]` | Good candidate for a future central `SapGuiOptions` / builder |
| `[LOGGING]` | Controls log output |
| `[TIMING]` | Controls timeouts, poll intervals, or settle periods |
| `[BEHAVIOUR]` | Controls functional behaviour (reuse, limits, etc.) |

---

## SapGuiClient — Factory Methods

### `SapGuiClient.Attach()`

```csharp
public static SapGuiClient Attach(
    SapLogAction? logAction = null,       // [CONFIG-CANDIDATE] [LOGGING]
    SapLogLevel   minLevel  = SapLogLevel.Debug,  // [CONFIG-CANDIDATE] [LOGGING]
    ILogger?      logger    = null)       // [CONFIG-CANDIDATE] [LOGGING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `logAction` | `null` (silent) | `[CONFIG-CANDIDATE]` `[LOGGING]` | Delegate receiving `(level, message, exception)`. Takes precedence over `logger`. |
| `minLevel` | `SapLogLevel.Debug` | `[CONFIG-CANDIDATE]` `[LOGGING]` | Filters messages sent to `logAction`. Ignored when `logger` is used (ILogger controls its own level). |
| `logger` | `null` (silent) | `[CONFIG-CANDIDATE]` `[LOGGING]` | MEL-compatible `ILogger` (Serilog, NLog, etc.). |

---

### `SapGuiClient.LaunchWithSso()`

```csharp
public static SapGuiClient LaunchWithSso(
    string        systemDescription,              // required — no default
    bool          reuseExistingSession = false,   // [CONFIG-CANDIDATE] [BEHAVIOUR]
    int           connectionTimeoutMs  = 30_000,  // [CONFIG-CANDIDATE] [TIMING]
    SapLogAction? logAction            = null,    // [CONFIG-CANDIDATE] [LOGGING]
    SapLogLevel   minLevel             = SapLogLevel.Debug, // [CONFIG-CANDIDATE] [LOGGING]
    ILogger?      logger               = null)    // [CONFIG-CANDIDATE] [LOGGING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `systemDescription` | _(required)_ | — | Entry name in SAP Logon Pad, e.g. `"PRD - Production"`. |
| `reuseExistingSession` | `false` | `[CONFIG-CANDIDATE]` `[BEHAVIOUR]` | `true` = return the already-open session; `false` = throw if a session already exists. |
| `connectionTimeoutMs` | `30_000` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Total time budget for SAP Logon to start and a ready session to appear. |
| `logAction` | `null` | `[CONFIG-CANDIDATE]` `[LOGGING]` | Same as in `Attach()`. |
| `minLevel` | `SapLogLevel.Debug` | `[CONFIG-CANDIDATE]` `[LOGGING]` | Same as in `Attach()`. |
| `logger` | `null` | `[CONFIG-CANDIDATE]` `[LOGGING]` | Same as in `Attach()`. |

---

### `SapGuiClient.GetSession()`

```csharp
public GuiSession GetSession(
    int connectionIndex = 0,   // [BEHAVIOUR]
    int sessionIndex    = 0)   // [BEHAVIOUR]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `connectionIndex` | `0` | `[BEHAVIOUR]` | 0-based index into the list of active connections. |
| `sessionIndex` | `0` | `[BEHAVIOUR]` | 0-based session index within the connection. |

---

## SapGuiClient — Health Check

### `SapGuiClient.HealthCheck()` / `EnsureHealthy()`

```csharp
public static HealthCheckResult HealthCheck()  // no parameters
public static void EnsureHealthy()             // no parameters
```

No configurable parameters. The five checks (process, scripting API, connections, sessions, session info) are hard-coded.

> **Config candidate:** Which checks to run, and whether to treat missing sessions as `WARN` vs `FAIL`, could be controlled by a `HealthCheckOptions` object.

---

## GuiSession — Wait & Poll Methods

### `WaitReady()`

```csharp
public void WaitReady(
    int timeoutMs = 30_000,  // [CONFIG-CANDIDATE] [TIMING]
    int pollMs    = 200)     // [CONFIG-CANDIDATE] [TIMING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `timeoutMs` | `30_000` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Maximum time to wait for `IsBusy` to clear. |
| `pollMs` | `200` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Interval between `IsBusy` checks. |

---

### `WaitForReadyState()`

```csharp
public void WaitForReadyState(
    int timeoutMs = 30_000,  // [CONFIG-CANDIDATE] [TIMING]
    int pollMs    = 200,     // [CONFIG-CANDIDATE] [TIMING]
    int settleMs  = 200)     // [CONFIG-CANDIDATE] [TIMING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `timeoutMs` | `30_000` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Total time budget. |
| `pollMs` | `200` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Busy-flag poll interval. |
| `settleMs` | `200` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Additional quiet period after `IsBusy` clears before returning. Guards against a brief second busy pulse during screen transitions. |

---

### `ElementExists()`

```csharp
public bool ElementExists(
    string id,
    int timeoutMs = 10_000,  // [CONFIG-CANDIDATE] [TIMING]
    int pollMs    = 200)     // [CONFIG-CANDIDATE] [TIMING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `timeoutMs` | `10_000` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | How long to poll for the element to appear. |
| `pollMs` | `200` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Poll interval. |

---

### `WaitUntilHidden()`

```csharp
public bool WaitUntilHidden(
    string id,
    int timeoutMs = 10_000,  // [CONFIG-CANDIDATE] [TIMING]
    int pollMs    = 200)     // [CONFIG-CANDIDATE] [TIMING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `timeoutMs` | `10_000` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | How long to poll for the element to disappear. |
| `pollMs` | `200` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Poll interval. |

---

## GuiSession — Retry

### `WithRetry()`

```csharp
public RetryPolicy WithRetry(
    int maxAttempts = 3,    // [CONFIG-CANDIDATE] [BEHAVIOUR]
    int delayMs     = 500)  // [CONFIG-CANDIDATE] [TIMING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `maxAttempts` | `3` | `[CONFIG-CANDIDATE]` `[BEHAVIOUR]` | Number of execution attempts. Must be ≥ 1. |
| `delayMs` | `500` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Sleep between attempts. |

Retries on `SapComponentNotFoundException` and `TimeoutException`. Never retries on `SapGuiNotFoundException` (fatal).

Also constructable directly:

```csharp
new RetryPolicy(maxAttempts: 3, delayMs: 500)
```

---

## GuiSession — Post-Login Popups

### `DismissPostLoginPopups()`

```csharp
public int DismissPostLoginPopups(
    int maxPopups = 5,       // [CONFIG-CANDIDATE] [BEHAVIOUR]
    int timeoutMs = 3_000)   // [CONFIG-CANDIDATE] [TIMING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `maxPopups` | `5` | `[CONFIG-CANDIDATE]` `[BEHAVIOUR]` | Maximum dialogs to dismiss in one call. Guards against infinite dialog loops. |
| `timeoutMs` | `3_000` ms | `[CONFIG-CANDIDATE]` `[TIMING]` | Per-popup wait time. Worst-case blocking = `maxPopups × timeoutMs + (maxPopups - 1) × 300 ms` ≈ 16.2 s with defaults. Reduce to speed up failure detection. |

---

## GuiSession — Event Monitoring

### `StartMonitoring()`

```csharp
public void StartMonitoring(
    int pollMs = 500)  // [TIMING]
```

| Parameter | Default | Tag | Notes |
|-----------|---------|-----|-------|
| `pollMs` | `500` ms | `[TIMING]` | Used only in the **polling fallback** path (when COM event sink cannot connect). Ignored when the COM sink is active. |

---

## GuiSession — Element Shortcuts with Defaults

The following typed accessors have a default `id` argument:

```csharp
public GuiStatusbar    Statusbar()                           // id fixed: "wnd[0]/sbar"
public GuiMainWindow   MainWindow()                          // id fixed: "wnd[0]"
public GuiToolbar      Toolbar(string id = "wnd[0]/tbar[1]") // [BEHAVIOUR] default tbar[1]
public GuiMenubar      Menubar()                             // id fixed: "wnd[0]/mbar"
public GuiUserArea     UserArea(string id = "wnd[0]/usr")    // [BEHAVIOUR] default usr
public GuiMessageWindow? GetActivePopup(int wndIndex = 1)   // [BEHAVIOUR] default wnd[1]
```

| Method | Default id / index | Tag | Notes |
|--------|-------------------|-----|-------|
| `Toolbar(id)` | `"wnd[0]/tbar[1]"` | `[BEHAVIOUR]` | Override to target `tbar[0]` (system toolbar). |
| `UserArea(id)` | `"wnd[0]/usr"` | `[BEHAVIOUR]` | Override for popup windows (`"wnd[1]/usr"`). |
| `GetActivePopup(wndIndex)` | `1` | `[BEHAVIOUR]` | Override for nested popups at `wnd[2]` etc. |

---

## Logging Types

### `SapLogLevel` Enum

```csharp
public enum SapLogLevel { Debug, Information, Warning, Error }
```

Maps 1:1 to `Microsoft.Extensions.Logging.LogLevel`. Use with `minLevel` to filter noise.

### `SapLogAction` Delegate

```csharp
public delegate void SapLogAction(SapLogLevel level, string message, Exception? exception);
```

Zero-dependency logging hook — no MEL package required in the consuming project.

---

## Summary: Config Candidates by Category

### Timing defaults (all `[CONFIG-CANDIDATE]`)

| Parameter | Method | Default |
|-----------|--------|---------|
| `connectionTimeoutMs` | `LaunchWithSso` | 30 000 ms |
| `timeoutMs` | `WaitReady` | 30 000 ms |
| `pollMs` | `WaitReady` | 200 ms |
| `timeoutMs` | `WaitForReadyState` | 30 000 ms |
| `pollMs` | `WaitForReadyState` | 200 ms |
| `settleMs` | `WaitForReadyState` | 200 ms |
| `timeoutMs` | `ElementExists` | 10 000 ms |
| `pollMs` | `ElementExists` | 200 ms |
| `timeoutMs` | `WaitUntilHidden` | 10 000 ms |
| `pollMs` | `WaitUntilHidden` | 200 ms |
| `delayMs` | `WithRetry` | 500 ms |
| `timeoutMs` | `DismissPostLoginPopups` | 3 000 ms |
| `pollMs` | `StartMonitoring` (fallback) | 500 ms |

### Behaviour defaults (all `[CONFIG-CANDIDATE]`)

| Parameter | Method | Default |
|-----------|--------|---------|
| `reuseExistingSession` | `LaunchWithSso` | `false` |
| `maxAttempts` | `WithRetry` | 3 |
| `maxPopups` | `DismissPostLoginPopups` | 5 |

### Logging (all `[CONFIG-CANDIDATE]`)

| Parameter | Methods | Default |
|-----------|---------|---------|
| `logAction` | `Attach`, `LaunchWithSso` | `null` (silent) |
| `minLevel` | `Attach`, `LaunchWithSso` | `SapLogLevel.Debug` |
| `logger` | `Attach`, `LaunchWithSso` | `null` (silent) |

---

## Potential `SapGuiOptions` Shape

If a central configuration object were introduced, it could look like:

```csharp
// Hypothetical — does not exist yet
public class SapGuiOptions
{
    // Logging
    public SapLogAction? LogAction     { get; set; }
    public SapLogLevel   MinLevel      { get; set; } = SapLogLevel.Debug;
    public ILogger?      Logger        { get; set; }

    // Connection
    public int  ConnectionTimeoutMs    { get; set; } = 30_000;
    public bool ReuseExistingSession   { get; set; } = false;

    // Wait defaults (applied when individual calls omit parameters)
    public int DefaultTimeoutMs        { get; set; } = 30_000;
    public int DefaultPollMs           { get; set; } = 200;
    public int DefaultSettleMs         { get; set; } = 200;
    public int ElementTimeoutMs        { get; set; } = 10_000;

    // Retry defaults
    public int RetryMaxAttempts        { get; set; } = 3;
    public int RetryDelayMs            { get; set; } = 500;

    // Post-login popup handling
    public int MaxPostLoginPopups      { get; set; } = 5;
    public int PopupTimeoutMs          { get; set; } = 3_000;
}
```

> This shape is a design exploration, not a committed API. See the `cprima/exploration` branch for ongoing work.
