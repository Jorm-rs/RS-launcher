# Rogue Squadron Direct Launcher

A small Windows companion launcher for an existing Rogue Squadron installation. The launcher source is available under the MIT license. It does not contain or distribute the game.

## What it does

- Launches `Rogue Squadron.EXE` from the same directory as the launcher.
- Shows an in-game-time (IGT) overlay at the lower-left of the game window. It reads the game's seconds counter at `0x00704CDC` and displays `IGT: MM:SS.fff`.
- Provides configurable in-game hotkeys for mission restart and process-memory dump.
- Saves its own settings and dump files under the current Windows user's Local AppData directory.
- Uses a compact, borderless launcher window that can be moved by dragging its non-button areas.

The HUD polls the IGT value every 10 ms and hides while the game is not the foreground application. There is no FPS counter or collision viewer in this version.

## Startup behavior and limits

The launcher starts the game's executable normally. It does **not** skip the 3D intro or the game's file/options menus, select a save, or load directly into a level. The save picker and the earlier direct-to-level experiment are not part of this launch candidate.

The mission-restart feature is designed for the supported `1.01.00` executable layout. Memory addresses can differ in other game versions; use the feature only with a compatible executable. This project has not been validated against every release or compatibility layer.

## Requirements

- Windows, 32-bit or 64-bit.
- A legally obtained game installation containing `Rogue Squadron.EXE`.
- To build from source: Windows PowerShell and the .NET Framework C# compiler (`csc.exe`) available in the standard .NET Framework directory.

## Build from source

1. Clone or download this repository.
2. Open PowerShell in the repository directory.
3. Run:

   ```powershell
   .\build.ps1
   ```

The script compiles the C# source into a 32-bit Windows GUI application named `RogueSquadronDirectLauncher.exe` beside the source files. The source, manifest, and build script are all included. The generated executable is ignored by Git and is not part of the source distribution. No external NuGet packages are required.

To run it, place the generated launcher executable beside your own `Rogue Squadron.EXE` and start the launcher. The game executable is not copied, modified, or redistributed by the build.

## In-game hotkeys

The default bindings are **§** (Shift+3 on a German keyboard) for mission restart and **F10** for a memory dump. Click a key box in the launcher and press a key or Ctrl/Alt/Shift combination to change it. Press **Escape** to cancel. The same combination cannot be assigned to both actions. Bare modifier keys and Windows keys are not supported.

Bindings are polled only while the game is the foreground application; they are not registered as system-wide shortcuts. Settings are saved in:

```text
%LOCALAPPDATA%\Rogue Squadron Direct Launcher\hotkeys.ini
```

### Mission restart

Restart signals a mission reload and restores the life count to three during that reload. For the supported executable layout, it writes mission-state and life-count values at `0x00704940`, `0x00704944`, and `0x00704D28` in the running game process.

### Memory dump

The dump hotkey captures a Windows minidump of the game process, including user-mode memory, thread information, handles, and the memory map. The launcher and HUD report when capture starts, its progress, and completion. Each capture creates a `.dmp` file and a companion `.txt` note in:

```text
%LOCALAPPDATA%\Rogue Squadron Direct Launcher\Dumps
```

Minidumps can be large and may contain information present in the game's process memory. Review and handle them as private data before sharing. They are generated locally and are not included in this repository.

## Game-code integrity and data handling

The launcher does not patch, replace, copy, or delete the game's executable or data files. It does not inject a DLL, write executable instruction bytes, or change memory-page protections. Mission restart intentionally changes only mission-state and life-count data values in the live game process. These values disappear when the game exits. The IGT reader and minidump capture read the game process.

The launcher writes only its own hotkey settings and memory-dump files under `%LOCALAPPDATA%\Rogue Squadron Direct Launcher`. It does not read or rewrite save files; the game keeps its normal save and profile behavior.

This repository contains only the launcher source, build files, documentation, and license. It contains no game executable, game assets, save files, Cheat Engine table, or user-generated memory dumps. Rogue Squadron and its game content remain the property of their respective rights holders. This independent utility is not affiliated with or endorsed by them.

## License

Launcher source is licensed under the MIT License; see [LICENSE](LICENSE). That license does not apply to the game or third-party content.
