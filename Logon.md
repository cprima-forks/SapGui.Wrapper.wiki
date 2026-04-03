# Logon

## Factory Methods

The library provides two entry points. Neither accepts a username or password parameter.

### `SapGuiClient.Attach()`

Attaches to a SAP GUI instance that is already running and has at least one open session. Does not open a connection or perform any logon. The method of logon (SSO, manual, scripted) is irrelevant to `Attach()`.

### `SapGuiClient.LaunchWithSso(string systemDescription, ...)`

Ensures `saplogon.exe` is running, opens a connection to the named SAP Logon Pad entry via `GuiApplication.OpenConnection(description, sync: true)`, and waits for a ready session. The XML documentation states:

> *"The target system entry must be configured in SAP Logon Pad and the system must allow SSO so that the connection completes without prompting for credentials."*

No username or password is passed at any point. The method throws `TimeoutException` if a ready session does not appear — which is the observable symptom when a credential dialog is blocking the connection.

---

## Credential Screen Fields

The SAP logon screen fields are standard SAP component paths. The library has no dedicated logon method, but the fields are reachable via the general-purpose element accessors:

| Field | SAP component path | Type |
|-------|--------------------|------|
| Client | `wnd[0]/usr/txtRSYST-MANDT` | `GuiTextField` |
| Username | `wnd[0]/usr/txtRSYST-BNAME` | `GuiTextField` |
| Password | `wnd[0]/usr/pwdRSYST-BCODE` | `GuiTextField` (password field) |
| Language | `wnd[0]/usr/txtRSYST-LANGU` | `GuiTextField` |

These paths appear in the library's own XML documentation comments as examples of `findById` usage. There is no `Login()` method and no `PasswordField()` shortcut on `GuiSession`.

`GuiPasswordField` is present as a value in the `SapComponentType` enum and is handled in the internal `WrapComponent()` dispatcher, but maps to `GuiTextField` — the same wrapper class covers both text and password fields, as noted in `GuiTextField.cs`:

> *"Also covers GuiPasswordField, GuiOkCodeField."*

---

## Password Change Popup

The library does not detect or handle the SAP password change dialog. There is no reference to it in `DismissPostLoginPopups()` or the internal `DismissPopup()` heuristics.

---

## `GuiApplication.OpenConnection()`

The underlying COM call used by `LaunchWithSso()`:

```csharp
public GuiConnection OpenConnection(string description, bool sync = true)
```

`description` is the system entry name as it appears in SAP Logon Pad (e.g. `"PRD - Production"`). `sync: true` causes the call to block until the logon screen or session is ready. This is a direct wrapper around the SAP COM `application.OpenConnection()` method and carries no authentication logic of its own.
