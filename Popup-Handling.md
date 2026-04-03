# Popup Handling

SAP GUI automation must deal with two fundamentally different kinds of popup windows.
Understanding the boundary between them is essential before reading any popup-handling code.

---

## Win32-native vs. SAP GUI Windows

When SAP GUI displays a dialog, it is rendered in one of two ways:

### SAP GUI Scripting Windows

These are windows that SAP GUI renders as part of its own object model.
They are addressable via the SAP GUI Scripting API and appear as children of the session tree:

```
wnd[0]          ← main window
wnd[1]          ← first modal dialog (most post-login popups land here)
wnd[2]          ← second modal dialog (nested popup)
```

Every element inside these windows — title, text lines, buttons, radio buttons — is reachable by a stable path such as `wnd[1]/tbar[0]/btn[0]` and is accessible through `session.findById(...)`.

The SAP GUI Scripting API is the **only reliable way** to interact with these windows in automation.

### Win32-native Windows

Some SAP GUI dialogs are rendered by Windows itself as plain Win32 message boxes, outside of the SAP Scripting object model entirely. These windows:

- Do **not** appear under `wnd[0]`, `wnd[1]`, etc.
- Are **not** reachable via `session.findById(...)` — calling it will throw or return nothing
- Must be handled via OS-level automation (e.g. `WScript.Shell.AppActivate` + `SendKeys`, or UiPath UI Automation activities)
- Are identified by their Win32 window title, not by a SAP component path

Common examples: certain session-timeout dialogs, some SAP Logon Pad notifications, and OS-level credential prompts.

> **Practical consequence:** A popup-handling loop that only polls `wnd[1]` via the Scripting API will silently miss any Win32-native dialog. The session appears to have no popup, while the window is actually blocking the foreground.

---

## What SapGui.Wrapper Provides

### `GetActivePopup(int wndIndex = 1)`

Attempts to find the window at `wnd[{wndIndex}]` and return it as a typed `GuiMessageWindow`.
Returns `null` if no window is found at that index.

```csharp
GuiMessageWindow? popup = session.GetActivePopup();        // checks wnd[1]
GuiMessageWindow? popup = session.GetActivePopup(wndIndex: 2); // checks wnd[2]
```

This method operates **exclusively within the SAP GUI Scripting API**. Win32-native windows are outside its scope.

### `DismissPostLoginPopups(int maxPopups = 5, int timeoutMs = 3_000)`

A convenience loop that calls `GetActivePopup()` repeatedly and attempts to dismiss each found popup.

```csharp
int dismissed = session.DismissPostLoginPopups();
int dismissed = session.DismissPostLoginPopups(maxPopups: 3, timeoutMs: 2_000);
```

| Parameter | Default | Notes |
|-----------|---------|-------|
| `maxPopups` | `5` | Maximum popups to dismiss before returning |
| `timeoutMs` | `3_000` ms | Time to wait for **each** popup before concluding none remain |
| poll interval | `200` ms | Hardcoded — interval between `GetActivePopup()` checks |
| inter-popup sleep | `300` ms | Hardcoded — pause after each dismissal before checking again |

Worst-case blocking time with defaults: `5 × 3 000 + 4 × 300 = 16 200 ms ≈ 16 s`

Returns the count of popups dismissed.

### `GuiMessageWindow`

The typed wrapper for a SAP popup window (`wnd[n]`). Key members:

| Member | Description |
|--------|-------------|
| `Title` | Window title text |
| `Text` | Concatenated text from standard SAP message fields (`txtMESSTXT1`–`txtMESSTXT4`), with fallback to the window's own `.Text` property |
| `GetButtons()` | Enumerates all `GuiButton` children of the window |
| `ClickOk()` | Sends VKey 0 (Enter) on the window |

### Internal `DismissPopup()` — Heuristic Dispatch

Called internally by `DismissPostLoginPopups()` for each found window.
Matches title and body text (both uppercased) against three hardcoded categories:

| Category | Title or text match | Action |
|----------|--------------------|-------------------------------------------------|
| Multiple Logon | `"MULTIPLE LOGON"` or `"ALREADY LOGGED ON"` | Click first of: "Continue", "OK", "Yes"; fallback to VKey 0 |
| License Expiration | `"LICENSE EXPIR"` | Click first of: "OK", "Continue"; fallback to VKey 0 |
| System Messages | `"SYSTEM MESSAGE"` or `"MESSAGE OF THE DAY"` | Click first of: "OK", "Continue"; fallback to VKey 0 |
| Single-button dialog | _(any title)_ — exactly one button found | Press that button |
| Generic fallback | _(any title)_ | Attempt to click a button labelled "OK" |
| Unrecognized multi-button | No match above | Return `false` — window left open |

Button matching is done by **displayed text** (case-insensitive), not by SAP path.

---

## Scope and Limitations

| Capability | Supported |
|------------|-----------|
| SAP Scripting windows (`wnd[n]`) | Yes |
| Win32-native windows | No |
| Post-login popup loop | Yes — `DismissPostLoginPopups()` |
| Popup detection mid-transaction | Via `GetActivePopup()` — caller must loop |
| Password change popup | Not detected |
| Multiple Logon — policy choice | Not supported; always clicks "Continue" |
| Configurable popup rules | Not supported; heuristics are hardcoded |
| Unrecognized popup handling | Returns `false`; caller must handle |
| Nested popups (`wnd[2]`) | Via `GetActivePopup(wndIndex: 2)` directly |

---

## Contrast: Heuristic vs. Configuration-Driven Approaches

The table below compares the approach implemented in SapGui.Wrapper against a configuration-driven pattern seen in more specialized SAP automation tooling.

| Aspect | SapGui.Wrapper (heuristic) | Configuration-driven approach |
|--------|---------------------------|-------------------------------|
| **Popup catalogue** | Hardcoded in C# source | Declared in an external configuration file (e.g. INI, JSON) |
| **Detection** | Substring match on title and body text | Per-rule conditions: title, body text, element existence — all ANDed |
| **Button selection** | By displayed button label ("OK", "Continue") | By explicit SAP component path (`wnd[1]/tbar[0]/btn[0]`) |
| **Text collection** | Four fixed SAP message fields (`txtMESSTXT1`–`4`) | Recursive tree walk of all children under `wnd[n]` |
| **Multiple Logon** | Always clicks "Continue" | Policy configurable per deployment: terminate / continue / abort |
| **Password change** | Not handled | Detected; signals caller without taking action |
| **Unknown popup** | Returns `false` | Configurable policy: `abort` or `skip` |
| **Action types** | Click button by text; VKey 0 fallback | Press element by path; select radio button by path; log-only; signal |
| **Win32-native popups** | Not handled | Declared in configuration; handled via `AppActivate` + `SendKeys` |
| **Adding new popup types** | Requires source code change | Add a section to the configuration file |
| **Language variants (DE/EN)** | Single set of English strings | Separate rules per locale |
| **Extensibility** | None without recompilation | Rules added at deployment time |

---

## Usage Example

```csharp
using var sap = SapGuiClient.LaunchWithSso("PRD - Production");
var session = sap.Session;

// Dismiss standard post-login popups via SAP Scripting API
int dismissed = session.DismissPostLoginPopups();

// Any Win32-native dialogs that appeared during login are NOT handled above.
// Handle them separately with OS-level automation before or after this call.

session.StartTransaction("MM60");
```
