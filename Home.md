# SapGui.Wrapper — Fork Notes

This wiki belongs to a personal fork of [alexrivax/SapGui.Wrapper](https://github.com/alexrivax/SapGui.Wrapper), a strongly-typed .NET wrapper around the SAP GUI Scripting COM API for use in UiPath Coded Workflows and other .NET automation contexts.

The pages here are **derivative findings** — analysis, documentation, and observations produced while exploring the upstream library from the perspective of a practitioner. They are not official documentation and do not represent the upstream author's intent.

---

## Pages

### [Configuration Reference](Configuration-Reference)
An analysis of every configurable method parameter in the library — logging, timeouts, retry, popup limits — assembled from reading the source. The upstream library has no dedicated configuration documentation; this page fills that gap and classifies parameters as config candidates.

### [Logon](Logon)
Documents how the library handles (and does not handle) logon. Covers the two factory methods (`Attach`, `LaunchWithSso`), the credential screen field paths, and the absence of username/password support.

### [Popup Handling](Popup-Handling)
Documents the library's built-in popup dismissal as found in the source, with emphasis on the boundary between SAP GUI Scripting windows (`wnd[n]`) and Win32-native dialogs. Contrasts the library's hardcoded heuristics against a configuration-driven approach, illustrated with an annotated INI ruleset drawn from independent field experience.

### [Session Targeting](Session-Targeting)
Documents the library's multi-session API — `CreateSession()`, `GetSession()`, `GuiSessionInfo` — and explains the `/o` isolation pattern as a practitioner technique for side-effect-free automation. The pattern itself is not described in the upstream documentation.

### [Fiori Migration: Adapter Pattern Candidates](Fiori-Adapter-Candidates)
Classifies every public method and property by how well its intent maps to a Fiori (browser-based) automation context. Identifies which parts of the API are candidates for a shared adapter interface and which are SAP GUI Scripting-specific with no Fiori equivalent.
