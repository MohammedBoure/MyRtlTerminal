# RtlTerminal

WPF application root, startup lifecycle, and project configuration for RtlTerminal.

## Files

- `App.xaml` — WPF application XAML entry definition.
- `App.xaml.cs` — Application startup, OS version gate, theme initialization, shell prelaunch, and performance probe handling.
- `AppVersion.cs` — Reads the application display version from assembly informational metadata.
- `AssemblyInfo.cs` — WPF theme assembly metadata and test assembly friend visibility (`RtlTerminal.RenderTests`).
- `RtlTerminal.csproj` — .NET 10 WPF project definition, ReadyToRun/PGO publish settings, ConPTY native assets, and bundled fonts.
