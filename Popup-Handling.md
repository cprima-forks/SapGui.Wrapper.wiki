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

## Configuration-Driven Rule File: Annotated Example

The INI file below illustrates what a full post-login popup ruleset looks like in practice.
It is included here as a concrete reference for the configuration-driven column in the contrast table above.

Each section represents one known popup. The section name (`popup.<name>.<locale>`) is the rule key.
Sections with `exclude=true` are declared but disabled; sections with `source=win32` are routed to OS-level handling rather than SAP Scripting.

```ini
[defaults]
; Maximum consecutive no-popup polls before giving up.
max_quiet_rounds     = 10
; Milliseconds between polls when no popup is present.
quiet_poll_ms        = 500
; What to do when a popup is found but no rule matches: abort | skip
unknown_popup_policy = abort

[popup.incomplete_name_address.de]
maturity=observed
transaction=S000
window=wnd[1]
_title=Ihr Name/Adresse ist unvollständig
title_contains=Ihr Name/Adresse ist unvollst
text_contains_1=Bitte pflegen Sie Ihre Adressdaten
message_line_1=wnd[1]/usr/txtGTEXTLINE1
message_line_2=wnd[1]/usr/txtGTEXTLINE2
button_continue=wnd[1]/usr/btnGOPTION1
button_ok=wnd[1]/tbar[0]/btn[0]
button_close=wnd[1]/tbar[0]/btn[12]
policy=continue
action_press=wnd[1]/usr/btnGOPTION1
normalize_transaction=SU3
normalize_command=/n

[popup.incomplete_name_address.en]
exclude=true

[popup.copyright_notice.de]
maturity=observed
transaction=S000
window=wnd[1]
title=Copyright
text_contains_1=Copyright(c) SAP AG
message_line_1=wnd[1]/usr/lbl[0,6]
message_line_2=wnd[1]/usr/lbl[0,7]
button_ok=wnd[1]/tbar[0]/btn[0]
button_close=wnd[1]/tbar[0]/btn[12]
policy=continue
action_press=wnd[1]/tbar[0]/btn[0]

[popup.copyright_notice.en]
exclude=true

[popup.last_logon_information.de]
maturity=observed
transaction=S000
window=wnd[1]
title=Anmeldeinformation
text_contains_1=Ihre letzte Anmeldung erfolgte am
message_line_1=wnd[1]/usr/txtSPOP-TEXTLINE1
message_line_2=wnd[1]/usr/txtSPOP-TEXTLINE2
button_continue=wnd[1]/usr/btnSPOP-OPTION1
button_ok=wnd[1]/tbar[0]/btn[0]
button_close=wnd[1]/tbar[0]/btn[12]
policy=continue
action_press=wnd[1]/usr/btnSPOP-OPTION1

[popup.last_logon_information.en]
exclude=true

[popup.logout_confirmation.de]
maturity=observed
transaction=S000
window=wnd[1]
title_contains=Abmelden
text_contains_1=Nicht gesicherte Daten werden verlorengehen.
text_contains_2=chten Sie sich abmelden
message_line_1=wnd[1]/usr/txtSPOP-TEXTLINE1
message_line_2=wnd[1]/usr/txtSPOP-TEXTLINE2
button_yes=wnd[1]/usr/btnSPOP-OPTION1
button_no=wnd[1]/usr/btnSPOP-OPTION2
button_ok=wnd[1]/tbar[0]/btn[0]
button_close=wnd[1]/tbar[0]/btn[12]
policy=abort
action_press=wnd[1]/usr/btnSPOP-OPTION2

[popup.logout_confirmation.en]
exclude=true

[popup.multiple_logon.de]
maturity=observed
transaction=S000
window=wnd[1]

title_contains=Mehrfach
text_contains_1=bereits angemeldet
text_contains_2=mehrmalige Anmeldung

message_line_1=wnd[1]/usr/txtMULTI_LOGON_TEXT

radio_continue_without_terminating=wnd[1]/usr/radMULTI_LOGON_OPT2
radio_terminate_existing=wnd[1]/usr/radMULTI_LOGON_OPT1
radio_abort_login=wnd[1]/usr/radMULTI_LOGON_OPT3

button_ok=wnd[1]/tbar[0]/btn[0]
button_close=wnd[1]/tbar[0]/btn[12]

policy=abort_login

[popup.multiple_logon.en]
exclude=true

; Password change dialog.
; Title is just "SAP" — too broad for text/title alone.
; detect_element pins the match to the presence of the new-password field.
; action_type=signal: the script does NOT type a new password. It emits
; RESULT=SIGNAL|TYPE=password_change_required to stdout and stops. The
; calling process is responsible for the actual password change.
[popup.password_change]
maturity=observed
title_contains=sap
detect_element=wnd[1]/usr/pwdRSYST-NCODE
action_type=signal
signal_type=password_change_required
sleep_ms=0

; ---------------------------------------------------------------------------
; Popups present in the UiPath SAP Navigate library but previously missing
; from this registry. All five are reachable via session.findById (SAP
; Scripting COM). Win32 ctrlid-only popups (connection error, scripting
; allow prompt, GuiXT) are pre-session and cannot be reached here.
; ---------------------------------------------------------------------------

; Information popup — SAP dismisses it automatically on many systems.
; action_type=log_only: collect the body text, emit it to the result, no click.
; If your system requires a click to dismiss, change action_type to continue
; and set action_press=wnd[1]/tbar[0]/btn[0].
[popup.information.de]
maturity=observed
title_contains=information
action_type=log_only
sleep_ms=200

[popup.information.en]
exclude=true

; System messages broadcast (EN)
[popup.system_messages.en]
maturity=observed
title_contains=system messages
action_press=wnd[1]/tbar[0]/btn[12]
policy=continue
sleep_ms=300

; System messages broadcast (DE)
[popup.system_messages.de]
maturity=observed
title_contains=systemnachrichten
action_press=wnd[1]/tbar[0]/btn[12]
policy=continue
sleep_ms=300

; Last logon date/time notification (DE)
; Button SPOP-OPTION1 = "Continue" (confirm the information).
[popup.last_logon_date.de]
maturity=observed
title_contains=anmeldung am sap system
action_press=wnd[1]/tbar[0]/btn[0]
policy=continue
sleep_ms=300

[popup.last_logon_date.en]
exclude=true

; Incoming document notification
[popup.incoming_documents.de]
maturity=observed
title_contains=info on incoming
action_press=wnd[1]/tbar[0]/btn[0]
policy=continue
sleep_ms=300

[popup.incoming_documents.en]
exclude=true

; Generic SAP error popup.
; UiPath addresses this with Win32 ctrlid='1'. Via SAP Scripting the same
; OK button is reachable as wnd[1]/tbar[0]/btn[0]. PressIfExists fails
; safely if the path differs on a specific SAP version.
[popup.error_generic.de]
maturity=observed
title_contains=fehler
action_press=wnd[1]/tbar[0]/btn[0]
policy=continue
sleep_ms=300

[popup.error_generic.en]
maturity=observed
title_contains=error
; Exclude from auto-match: title 'error' is too broad — let the catch-all
; handle it, or narrow with text_contains_1 for your specific errors.
exclude=true

; ---------------------------------------------------------------------------
; Win32-native popups — not reachable via SAP scripting COM.
; These are dialogs raised by saplogon.exe / sapgui.exe outside of any
; session (e.g. session-timeout, scripting-not-enabled prompts).
;
; source=win32   routes the section to FindMatchingWin32Rule / ExecuteWin32Rule
;                and skips it in the SAP scripting dispatch (FindMatchingRule).
; title_contains matched via WScript.Shell.AppActivate (substring, case-insensitive
;                on most Windows versions). AppActivate also brings the window to
;                the foreground, so SendKeys lands on the right target.
; action_key     SendKeys string to dismiss: {ENTER}, %{F4}, etc.
; sleep_ms       post-action pause (same semantics as SAP sections).
;
; Use Dump-SapWindow.ps1 to capture exact window titles from a live session,
; then update title_contains below and change maturity to observed.
; Set exclude=true to disable a section without removing it.
; ---------------------------------------------------------------------------

[popup.session_timeout.win32]
source=win32
maturity=suspected
; SAP GUI is too broad — AppActivate would match any window whose title
; contains this substring, including the main SAP GUI frame.
; Use Dump-SapWindow.ps1 to capture the exact timeout dialog title,
; replace title_contains below, and remove the exclude line.
exclude=true
title_contains=SAP GUI
action_key={ENTER}
sleep_ms=300

[popup.session_timeout_logon.win32]
source=win32
maturity=suspected
; SAP Logon is too broad for the same reason.
; Confirm the exact title against a live timeout event, then remove exclude.
exclude=true
title_contains=SAP Logon
action_key={ENTER}
sleep_ms=300
```

### Key fields

| Field | Applies to | Meaning |
|-------|-----------|---------|
| `maturity` | all | `observed` = confirmed on a live system; `suspected` = not yet verified |
| `exclude` | all | `true` = section present but disabled |
| `source` | win32 only | Routes section to OS-level handling; SAP Scripting dispatch ignores it |
| `title_contains` | all | Case-insensitive substring match against the window title |
| `text_contains_1/2` | SAP | AND-conditions against recursive body text |
| `detect_element` | SAP | SAP component path that must exist for the rule to match |
| `action_type` | SAP | `signal` = stop and notify caller; `log_only` = collect text, no action |
| `action_press` | SAP | SAP component path to press for dismissal |
| `action_key` | win32 | `SendKeys` string (e.g. `{ENTER}`, `%{F4}`) |
| `policy` | SAP | `continue` = loop continues; `abort` / `abort_login` = loop stops |
| `sleep_ms` | all | Post-action pause before re-checking |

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
