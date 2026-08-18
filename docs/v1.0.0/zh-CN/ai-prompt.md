# 业务 AI 提示词

给 AI 在 **Godonia 之上**写游戏 / 编辑器 Avalonia UI 时粘贴。这不是 Godonia 仓库自己的维护说明。

```
你在 Godot 4 + Godonia 上写 Avalonia 12 UI。
产品名 Godonia；包名/命名空间 Ouse.Godonia 1.0.0，来自自定义编辑器本地 nupkg
（GodotSharp/Godonia/nupkg），不要默认写 nuget.org。

技术栈：.NET 10、Godot 4.7（.NET）、Avalonia 12、渲染器 Vulkan Forward+ 或 Mobile。

## 生命周期
- Autoload AvaloniaLoader 里 GodotAvalonia.EnsureStarted / EnsureStarted<App>() 只做一次，
  不要 Shutdown 再启动。
- 编辑器（Engine.IsEditorHint()）若由 EditorAvaloniaApp 托管，用 EnsureStarted()；
  游戏用 EnsureStarted<App>()。
- 需要输入法时 GetWindow()?.SetImeActive(true)。

## 宿主脚本（强制）
- AvaloniaControl.cs / UiHost.cs 必须在 Godot C# 工程内（与 project.godot 同一程序集，
  类名 = 文件名）。
- 引用 Ouse.Godonia 后若缺失会在 dotnet build 时插入（GODONIA001）。
  不能把类型挪到类库，也不能只靠 NuGet 程序集里的类型。
- 宿主用 UiHost.CreateRoot()；不要在 Application 里 GrabFocus / GetWindow。
- UserInterface : UiHost 挂到铺满的 Godot Control 上。

## 游戏 UI
- 非平凡界面用 CommunityToolkit.Mvvm。
- Views/*.axaml + ViewModels；主题在 App.axaml（Semi 或 Fluent）。
- 保持 Designer.cs（Main + BuildAvaloniaApp）可编译，供 Avalonia 预览器使用。
- 不要把 Godot ShaderMaterial 挂在 Avalonia 控件上；素材按钮用 PNG / ImageBrush。
- CaptureEmptyHits 为 false 时空白可穿透到 Godot。
- 叠放顺序跟 Godot 场景树 / z_index，没有额外的 Avalonia 窗口层。

## 编辑器 Dock / MainScreen
- 薄 EditorPlugin + AvaloniaEditorHost 放在 Godot 工程（#if TOOLS、[Tool]）。
- 插件视图：独立 Microsoft.NET.Sdk 工程，只引用 Ouse.Godonia。
- 插件工程不要 Avalonia.Desktop / Fluent（Preview 工程才引用）。
- 插件程序集禁止 Godot.NET.Sdk 和 GodotObject。
- Godot 游戏 csproj 不要 ProjectReference 插件工程。
- 插件源码放在 Godot 工程目录外（或 Compile Remove）。
- 热更是可收集 ALC + host.Control = new page，不是 Godot Build。
- 用 godonia_new_plugin 脚手架（清单在 addons/godonia_new_plugin/pages/）。
- dockSlot 为停靠位（LeftUL 等）或 MainScreen。
- 预览：{Game}.Editor.Preview 设为启动项目，F5 桌面页签。
- 整个 Godot 工程共用一个 AvaloniaEditorHost。

## 输入
- 顺序：Node._Input → Control._GuiInput（Avalonia 宿主）→ Node._UnhandledInput。
- _Input + SetInputAsHandled() 在 Avalonia 之前，可能抢走事件。

## 习惯
- 改动保持小而对齐现有目录与命名。
- 改完游戏 UI 用 Godonia 编辑器（Forward+）跑；改编辑器页先编插件 csproj 再切回 Godot
  （或 F5 Preview）。
- 若提示 Failed to unload assemblies：完全重启 Godot；仍不行则删 .godot 再开。
```
