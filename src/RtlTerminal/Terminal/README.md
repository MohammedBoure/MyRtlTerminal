# Terminal

ConPTY session management, VT terminal buffer, environment configuration, and RTL text layout helpers.

## Files

- `ConPtySession.cs` — Bundled ConPTY host loader, pseudoconsole creation, process launch, resize, read/write, and cleanup.
- `ConPtySession.Input.cs` — Cancellable input writing with dedicated-thread synchronous I/O cancellation support.
- `SmartRtl.cs` — Bidirectional span detection and RTL ordering rules for mixed terminal and TUI lines.
- `TerminalBuffer.cs` — ANSI/VT sequence parser, screen and alternate buffer state, scrollback, and snapshot generation.
- `TerminalBuffer.Reflow.cs` — Soft-wrapped paragraph reflow during terminal viewport resizing.
- `TerminalEnvironment.cs` — Child process environment setup (`COLORTERM`, `TERM_PROGRAM`, `PROMPT`, `WSLENV`, and `POWERSHELL_UPDATECHECK=Off`).
- `TerminalWordWrap.cs` — Presentation-only word wrap reflow for soft-wrapped RTL paragraphs.
