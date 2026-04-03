# SapGui.Wrapper Wiki

A strongly-typed .NET wrapper around the SAP GUI Scripting COM API, designed for use in UiPath Coded Workflows and other .NET automation contexts. Targets `net461` and `net6.0-windows`.

---

## Pages

### [Configuration Reference](Configuration-Reference)
Every configurable method parameter in the library — logging, timeouts, retry, popup limits — collected in one place. Includes a classification of parameters as config candidates and a hypothetical `SapGuiOptions` shape.

### [Popup Handling](Popup-Handling)
How the library detects and dismisses SAP GUI post-login popups. Explains the fundamental boundary between SAP GUI Scripting windows (`wnd[n]`) and Win32-native dialogs, documents the built-in heuristic dispatch, and contrasts it with a configuration-driven approach including an annotated INI ruleset.

### [Session Targeting](Session-Targeting)
How to create and address individual sessions. Covers the `/o` isolation pattern, the session object model, `CreateSession()`, `GetSession()`, session identification via `GuiSessionInfo`, and a complete isolated automation example.
