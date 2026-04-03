# Event Model

`GuiSession` exposes five events that fire around SAP server round-trips. Monitoring must be started explicitly; no events fire until `StartMonitoring()` is called.

---

## Events

```csharp
public event EventHandler<SessionChangeEventArgs>?    Change;
public event EventHandler?                            Destroy;
public event EventHandler<AbapRuntimeErrorEventArgs>? AbapRuntimeError;
public event EventHandler<StartRequestEventArgs>?     StartRequest;
public event EventHandler<EndRequestEventArgs>?       EndRequest;
```

| Event | Fires when |
|-------|-----------|
| `StartRequest` | A server round-trip begins (idle → busy transition) |
| `EndRequest` | A server round-trip ends (busy → idle transition), before `Change` |
| `Change` | After a round-trip completes |
| `AbapRuntimeError` | Status bar `MessageType` is `"A"` (ABAP abend) after a round-trip |
| `Destroy` | The session can no longer be accessed (window closed or connection terminated) |

---

## EventArgs Types

### `SessionChangeEventArgs`

```csharp
public sealed class SessionChangeEventArgs : EventArgs
{
    public string Text         { get; }  // status bar text after round-trip
    public string FunctionCode { get; }  // SAP function code e.g. "BACK", "EXEC"
    public string MessageType  { get; }  // 'S', 'W', 'E', 'A', or empty
}
```

### `StartRequestEventArgs`

```csharp
public sealed class StartRequestEventArgs : EventArgs
{
    public string Text { get; }  // supplemental text at moment request started
}
```

### `EndRequestEventArgs`

```csharp
public sealed class EndRequestEventArgs : EventArgs
{
    public string Text         { get; }  // status bar text after round-trip
    public string FunctionCode { get; }  // SAP function code that ended the round-trip
    public string MessageType  { get; }  // status bar message type character
}
```

### `AbapRuntimeErrorEventArgs`

```csharp
public sealed class AbapRuntimeErrorEventArgs : EventArgs
{
    public string Message { get; }  // status bar or window title text at time of error
}
```

`MessageType` values: `S` = success, `W` = warning, `E` = error, `A` = abend.

---

## Starting and Stopping Monitoring

```csharp
public void StartMonitoring(int pollMs = 500)
public void StopMonitoring()
```

`StartMonitoring()` is idempotent — subsequent calls are no-ops. `pollMs` is only used in the polling fallback path (see below).

`StopMonitoring()` is called automatically by `GuiSession.Dispose()`.

---

## Two Delivery Mechanisms

`StartMonitoring()` attempts to connect a COM event sink first. If that fails, it falls back to a polling thread.

```csharp
var sink = new GuiSessionComSink(this, RawObject);
if (sink.IsConnected)
    _comSink = sink;
else
{
    sink.Dispose();
    _monitor = new SessionEventMonitor(this, pollMs);
}
```

### COM Event Sink (`GuiSessionComSink`)

Implements `IReflect` and connects to the SAP GUI COM session object via `IConnectionPointContainer`. SAP GUI calls `IDispatch::Invoke` on the sink; the sink routes by DISPID or event name to the five handlers.

DISPID mapping:

| DISPID | Name | Handler |
|--------|------|---------|
| 1 | `CHANGE` | `HandleChange()` |
| 2 | `DESTROY` | `HandleDestroy()` |
| 3 | `ABAPRUNTIMEERROR` | `HandleAbapRuntimeError()` |
| 4 | `SYSTEMERROR` | not forwarded |
| 5 | `STARTREQUEST` | `HandleStartRequest()` |
| 6 | `ENDREQUEST` | `HandleEndRequest()` |

`HandleChange()` also fires `AbapRuntimeError` when `MessageType == "A"`.

Cleanup: `Dispose()` calls `Unadvise()` on every connected connection point.

### Polling Fallback (`SessionEventMonitor`)

A background daemon thread (`"SapGuiSessionMonitor"`) polling `session.IsBusy` every `pollMs` ms.

| Transition | Events fired | `FunctionCode` |
|-----------|-------------|----------------|
| `!busy → busy` | `StartRequest` | empty string |
| `busy → !busy` | `EndRequest`, `Change` (and `AbapRuntimeError` if `MessageType == "A"`) | empty string |
| accessing session throws | `Destroy`, thread exits | — |

---

## COM Sink vs. Polling Fallback

| Aspect | COM Sink | Polling Fallback |
|--------|----------|-----------------|
| `FunctionCode` in `Change` | populated | empty string |
| `FunctionCode` in `EndRequest` | populated | empty string |
| `StartRequest.Text` | populated | empty string |
| `MessageType` | populated | populated (read from statusbar) |
| Event timing | real-time from COM | delayed by poll interval |
| `Destroy` detection | COM Destroy event | exception when accessing session |
| Threading | COM callback thread | background daemon thread |
| Activation condition | `IConnectionPointContainer` available | COM sink not connected |
