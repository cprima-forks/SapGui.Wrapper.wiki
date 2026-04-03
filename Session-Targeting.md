# Session Targeting and Isolation

SAP GUI supports multiple parallel sessions within a single connection.
Targeting a specific session — rather than always using the first one — is the foundation of isolated automation: each logical unit of work operates on its own session and cannot be disturbed by what another session is doing.

---

## The `/o` Pattern: Session-Level Isolation

SAP's command-field prefix `/o` opens the current transaction (or a named one) in a **new parallel session** on the same connection:

```
/o          → opens a new session at the Easy Access menu
/oMM60      → opens MM60 directly in a new session
```

From an automation perspective this is analogous to opening an incognito browser tab: the new session starts clean (Easy Access menu or a specific transaction), shares the same logon credentials and client, but has its own screen state, active transaction, and dynpro stack. Navigation or errors in one session do not affect the other.

**Practical consequence:** If each automation task begins with `/o` and holds a reference to that specific session, side-effects between tasks are eliminated. A task that crashes mid-transaction leaves its session dirty without contaminating any other task's session.

---

## The Session Object Model

```
SapGuiClient
└── GuiApplication
    └── GuiConnection  [0]          ← one connection = one SAP logon
        ├── GuiSession [0]          ← original session
        ├── GuiSession [1]          ← opened via /o or CreateSession()
        └── GuiSession [2]          ← ...
```

All sessions under a connection share the same system, client, and user. They are distinguished by their 0-based index within the connection's `Children` collection.

---

## Creating a New Session

### `session.CreateSession()`

```csharp
public void CreateSession() => Invoke("CreateSession");
```

Calls the SAP COM `CreateSession()` method on the current session. Equivalent to typing `/o` in the command field and pressing Enter.

**Returns immediately** — the new session is not yet available when the method returns. Retrieve it by polling `GetSessions()` after the call:

```csharp
using var sap = SapGuiClient.Attach();
var session = sap.Session;

var connection = sap.Application.GetFirstConnection();
var countBefore = connection.GetSessions().Count;

session.CreateSession();

// Poll until the new session appears
var deadline = DateTime.UtcNow.AddSeconds(10);
GuiSession? newSession = null;
while (DateTime.UtcNow < deadline)
{
    var sessions = connection.GetSessions();
    if (sessions.Count > countBefore)
    {
        newSession = sessions[sessions.Count - 1];
        break;
    }
    Thread.Sleep(200);
}
if (newSession is null) throw new TimeoutException("New session did not appear.");
```

> No helper method for this pattern exists in the library — the polling loop is caller responsibility.

### `session.StartTransaction("/o...")` 

`StartTransaction` accepts any valid command-field string, including `/o` prefixes:

```csharp
session.StartTransaction("/o");        // new session at Easy Access menu
session.StartTransaction("/oMM60");    // new session opened directly at MM60
```

The mechanics are identical to `CreateSession()`: the command is typed into `wnd[0]/tbar[0]/okcd` and VKey 0 is sent. The resulting session must be retrieved from `GetSessions()` afterwards.

---

## Targeting a Specific Session

### `sap.GetSession(connectionIndex, sessionIndex)`

```csharp
public GuiSession GetSession(int connectionIndex = 0, int sessionIndex = 0)
```

The primary way to obtain a session by position. Both indices are 0-based.

```csharp
var session0 = sap.GetSession();          // connection 0, session 0 (default)
var session1 = sap.GetSession(0, 1);      // connection 0, session 1
var session2 = sap.GetSession(0, 2);      // connection 0, session 2
```

The logger is injected automatically when using this method; sessions obtained directly from `GuiConnection.GetSession()` do not carry the logger.

Throws `IndexOutOfRangeException` if the indices do not exist.

### `connection.GetSessions()` / `connection.GetSession(index)`

```csharp
public IReadOnlyList<GuiSession> GetSessions()
public GuiSession GetSession(int index)
```

`GetSessions()` returns a snapshot of all sessions on the connection at the moment of the call. The list changes if sessions are created or closed between calls.

```csharp
var connection = sap.Application.GetFirstConnection();
var sessions   = connection.GetSessions();

Console.WriteLine($"{sessions.Count} sessions open");
foreach (var s in sessions)
    Console.WriteLine($"  {s.Info}");  // System=GP1 Client=450 User=AUTOMATION TCode=SESSION_MANAGER
```

### `sap.Application.ActiveSession`

```csharp
public GuiSession ActiveSession { get; }
```

Returns the session that currently has focus in the SAP GUI window. Useful for confirmation, less useful for targeted automation because focus can shift unexpectedly.

---

## Session Identification

There is no session number property on `GuiSession`. Sessions are identified by:

| Identifier | How to read | Stable? |
|-----------|-------------|---------|
| **Index** in `GetSessions()` list | position in `IReadOnlyList<GuiSession>` | Stable while session list does not change |
| **`session.Id`** | `"wnd[0]"`, `"wnd[1]"`, ... | Stable for the lifetime of the session |
| **`session.Info.Transaction`** | Active TCode, e.g. `"MM60"` | Changes as you navigate |
| **`session.Info.SystemName`** | SID, e.g. `"GP1"` | Same for all sessions on a connection |
| **`session.Info.User`** | Logged-on user | Same for all sessions on a connection |
| **`session.Info.ScreenNumber`** | Current dynpro number | Changes as you navigate |

`GuiSessionInfo` fields:

```csharp
session.Info.SystemName         // e.g. "GP1"
session.Info.Client             // e.g. "450"
session.Info.User               // e.g. "AUTOMATION"
session.Info.Language           // e.g. "DE"
session.Info.Transaction        // e.g. "MM60"
session.Info.Program            // active ABAP program name
session.Info.ScreenNumber       // current dynpro number
session.Info.ApplicationServer  // server hostname
```

All fields are strings. All return empty string `""` on failure rather than throwing.

---

## Isolated Automation Pattern

The following pattern creates a fresh session for a task, runs the task on that session, and leaves the original session untouched:

```csharp
using var sap = SapGuiClient.Attach();
var baseSession = sap.Session;

// --- open an isolated session ---
var connection  = sap.Application.GetFirstConnection();
var countBefore = connection.GetSessions().Count;

baseSession.CreateSession();

var deadline = DateTime.UtcNow.AddSeconds(10);
GuiSession? taskSession = null;
while (DateTime.UtcNow < deadline)
{
    var sessions = connection.GetSessions();
    if (sessions.Count > countBefore)
    {
        taskSession = sessions[sessions.Count - 1];
        break;
    }
    Thread.Sleep(200);
}
if (taskSession is null) throw new TimeoutException("Session did not appear.");

// Inject logger (sessions from GetSessions() do not carry it automatically)
// Use sap.GetSession(0, countBefore) instead to get logger injection for free.
taskSession = sap.GetSession(0, countBefore);

// --- run the task in isolation ---
taskSession.StartTransaction("MM60");
taskSession.WaitReady();
// ... automation logic ...

// --- baseSession is undisturbed ---
Console.WriteLine($"Base session still at: {baseSession.Info.Transaction}");
```

---

## Scope and Limitations

| Capability | Status |
|-----------|--------|
| Create new session | `CreateSession()` or `/o` prefix in `StartTransaction()` |
| Target session by index | `GetSession(connIdx, sessIdx)` |
| Target session by name / transaction | Not supported — enumerate and filter manually |
| Logger injection on retrieved sessions | Only via `sap.GetSession()`; not via `connection.GetSession()` |
| Wait for new session to appear | No built-in helper — caller must poll |
| `Dispose()` closes the SAP window | No — releases the COM wrapper only; window stays open |
| Multiple connections | `GetConnections()` returns all; `GetSession(connIdx, sessIdx)` addresses them |
