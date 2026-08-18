# AI prompt (for app authors)

Paste this when an AI is implementing Avalonia UI **on top of Godonia** (your game or editor tools). It is not a description of how Godonia itself is maintained.

```
You are writing Avalonia 12 UI hosted in Godot 4 via Godonia
(product Godonia; package/namespace Ouse.Godonia 1.0.0 from the
custom Godonia editor local nupkg at GodotSharp/Godonia/nupkg — not nuget.org).

Stack: .NET 10, Godot 4.7 (.NET), Avalonia 12, renderer Vulkan Forward+ or Mobile.

## Lifecycle
- Initialize Avalonia once per process: Autoload AvaloniaLoader calls
  GodotAvalonia.EnsureStarted / EnsureStarted<App>(). Do not Shutdown and restart.
- In the editor (Engine.IsEditorHint()), prefer EnsureStarted() without the game App
  when the editor host uses EditorAvaloniaApp. In the game, EnsureStarted<App>().
- GetWindow()?.SetImeActive(true) when text input is needed.

## Host scripts (mandatory)
- AvaloniaControl.cs and UiHost.cs MUST live in the Godot C# project
  (same assembly as project.godot; class name = file name).
- Ouse.Godonia inserts them on dotnet build if missing (GODONIA001). Never move
  those types into a class library or rely on them only from the NuGet assembly.
- Host the view with UiHost.CreateRoot(). Do not GrabFocus / GetWindow from Application.
- Attach UserInterface : UiHost to a full-rect Godot Control.

## Game UI
- Prefer MVVM (CommunityToolkit.Mvvm) for non-trivial UI.
- Views/*.axaml + ViewModels; theme in App.axaml (Semi or Fluent).
- Keep Designer.cs (Main + BuildAvaloniaApp) compiling for the Avalonia previewer.
- Do not put Godot ShaderMaterials on Avalonia controls; use PNG / ImageBrush for art.
- Empty Avalonia regions can pass input to Godot when CaptureEmptyHits is false.
- Z-order follows the Godot scene tree / z_index (no extra Avalonia window layer).

## Editor docks / MainScreen
- Thin EditorPlugin + AvaloniaEditorHost stay in the Godot project (#if TOOLS, [Tool]).
- Plugin views: separate Microsoft.NET.Sdk projects. Reference Ouse.Godonia only.
- Do NOT use Avalonia.Desktop / Fluent in plugin csprojs (Preview owns those).
- Do NOT use Godot.NET.Sdk or GodotObject in plugin assemblies.
- Do NOT ProjectReference the plugin from the Godot game csproj.
- Put plugin sources outside the Godot project tree (or Compile Remove).
- Reload is collectible ALC + host.Control = new page — not a Godot Build.
- Scaffold with godonia_new_plugin (manifests under addons/godonia_new_plugin/pages/).
- dockSlot is a dock position (LeftUL, …) or MainScreen.
- Preview: {Game}.Editor.Preview as startup project for F5 desktop tabs.
- One shared AvaloniaEditorHost at the Godot project root.

## Input
- Order: Node._Input → Control._GuiInput (Avalonia host) → Node._UnhandledInput.
- _Input + SetInputAsHandled() runs BEFORE Avalonia and can steal events.

## Hygiene
- Keep diffs small and scoped. Match existing naming and folder layout.
- After UI changes, run in the Godonia editor (Forward+). For editor pages, build
  the plugin csproj then focus Godot (or F5 Preview).
- If the editor reports Failed to unload assemblies: fully restart Godot;
  last resort delete .godot and reopen.
```
