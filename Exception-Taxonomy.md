# Exception Taxonomy

The library defines two custom exception types. All other exceptions that propagate to callers are standard .NET types (`InvalidOperationException`, `TimeoutException`, `IndexOutOfRangeException`, `ArgumentOutOfRangeException`).

---

## Custom Exception Types

### `SapGuiNotFoundException`

```csharp
public class SapGuiNotFoundException : Exception
{
    public SapGuiNotFoundException(string message)
    public SapGuiNotFoundException(string message, Exception inner)
}
```

Thrown when the SAP GUI application itself is unreachable — process not running, scripting not enabled, or `saplogon.exe` could not be started.

### `SapComponentNotFoundException`

```csharp
public class SapComponentNotFoundException : Exception
{
    public SapComponentNotFoundException(string componentId)
    public SapComponentNotFoundException(string componentId, Exception inner)
}
```

Thrown when `FindById` cannot locate a component at the given ID path in the current session. The message is auto-formatted from `componentId`.

---

## Where Each Is Thrown

### `SapGuiNotFoundException`

| Location | Context | Inner exception |
|----------|---------|----------------|
| `SapRot.cs` | ROT lookup fails and fallback technique also fails | The original COM exception |
| `SapGuiClient.LaunchWithSsoCore` | `Process.Start("saplogon.exe")` fails | The `Process.Start` exception |
| `SapGuiClient.LaunchWithSsoCore` | SAP GUI started but did not register in the ROT within `connectionTimeoutMs` | None |

### `SapComponentNotFoundException`

| Location | Context | Inner exception |
|----------|---------|----------------|
| `GuiSession.FindById` | `Invoke("FindById", id)` returns `null` | None |
| `GuiSession.FindById` | `Invoke("FindById", id)` throws a non-`SapComponentNotFoundException` | The original exception |
| `GuiSession.FindByIdDynamic` | Same conditions as above | Same |
| `GuiUserArea.FindById` | Same conditions, relative ID path | Same |

### `InvalidOperationException` (System)

| Location | Message |
|----------|---------|
| `GuiSession.ActiveWindow` | `"Could not retrieve ActiveWindow."` |
| `GuiSession.FindById<T>` | `"Component '{id}' is of type '{typeName}', not '{T}'."` |
| `GuiApplication.ActiveSession` | `"No active SAP GUI session found."` |
| `GuiApplication.GetConnections` | `"Cannot read SAP GUI connections."` |
| `GuiApplication.GetFirstConnection` | `"No active SAP GUI connections found."` |
| `GuiApplication.OpenConnection` | `"OpenConnection returned null for '{description}'."` |
| `GuiConnection.GetSessions` | `"Cannot read SAP GUI sessions."` |
| `GuiConnection.GetFirstSession` | `"No active sessions on this connection."` |
| `GuiUserArea.FindById<T>` | `"Component '{id}' is of type '{typeName}', not '{T}'."` |
| `SapGuiClient.LaunchWithSsoCore` | `"A session for '{system}' is already open..."` (when `reuseExistingSession: false`) |
| `SapGuiClient.LaunchWithSsoCore` | `"Failed to open SSO connection to '{system}'..."` |
| `SapGuiClient.EnsureHealthy` | `"SAP GUI health check failed:..."` |
| `GuiMessageWindow.ClickButton` | `"No button with text containing '{text}' found in popup."` |

### `TimeoutException` (System)

| Location | Condition |
|----------|-----------|
| `GuiSession.WaitReady` | Session still busy after `timeoutMs` |
| `GuiSession.WaitForReadyState` | Session still busy after `timeoutMs` |
| `GuiSession.WaitForReadyState` | Session becomes busy again during settle period |
| `GuiSession.WaitForReadyState` | Main window not accessible after ready state | 
| `SapGuiClient.LaunchWithSsoCore` | Connection opened but no ready session appeared within `connectionTimeoutMs` |

---

## `RetryPolicy` Exception Handling

`RetryPolicy.Run()` and `RetryPolicy.Run<T>()` apply the same logic:

| Exception type | Behaviour |
|----------------|-----------|
| `SapGuiNotFoundException` | Rethrown immediately — never retried |
| `SapComponentNotFoundException` | Retried up to `MaxAttempts`; rethrown after final attempt |
| `TimeoutException` | Retried up to `MaxAttempts`; rethrown after final attempt |
| Any other exception | Not caught — propagates immediately |

Between retried attempts, the policy sleeps `DelayMs` ms and logs a warning with the attempt number.

`RetryPolicy` itself throws `ArgumentOutOfRangeException` from its constructor if `maxAttempts < 1` or `delayMs < 0`.

---

## Exception Flow Through `FindById`

```
session.FindById("wnd[0]/usr/txtFoo")
  └─ Invoke("FindById", id)
       ├─ returns null          → SapComponentNotFoundException(id)
       ├─ throws SapComponentNotFoundException  → rethrown as-is
       └─ throws anything else  → SapComponentNotFoundException(id, ex)
```

`FindById<T>()` adds one further layer: if the component is found but cannot be cast to `T`, it throws `InvalidOperationException` (not `SapComponentNotFoundException`).

---

## Silent Failures

Several locations swallow exceptions and return a neutral value rather than throwing:

| Location | What is swallowed | Return value |
|----------|-------------------|-------------|
| `GuiSessionInfo.Get(property)` | Any exception reading a COM property | `""` (empty string) |
| `GuiGridView` property getters | Any exception reading COM collections | `0`, `""`, or empty list |
| `GuiTable.ColumnCount` | Reflection failure on `Columns` | `0` |
| `GuiMessageWindow` text helpers | Any COM read exception | `""` |
| `SapGuiClient.HealthCheck` | Exceptions per check step | `FAIL:` or `WARN:` finding entry |
| `GuiSession.Dispose` | COM errors during `ReleaseComObject` | — |
| `SapGuiClient.Dispose` | COM errors during `ReleaseComObject` | — |
