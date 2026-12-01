# Rogue Squadron Direct Launcher

A lightweight Windows launcher and in-game overlay for Rogue Squadron. The public repository contains the complete launcher source, build instructions, and a prebuilt Windows release.

## Start the game

Download `RogueSquadronDirectLauncher.exe` from the [launch-candidate release](https://github.com/Jorm-rs/RS-launcher/releases/download/launch-candidate-1/RogueSquadronDirectLauncher.exe), or build it from source below. Place the launcher beside your own `Rogue Squadron.EXE` and run it. Click **Launch Rogue Squadron** to start the game. The game follows its normal opening sequence; choose your profile and level through the game's menus.

The borderless launcher remains open while the game runs. Drag its background to move it; the window controls minimize or close it. The launcher is per-monitor DPI aware. Game resolution, fullscreen mode, and alt-tab behavior are controlled by the game and its display configuration. The IGT overlay hides while the game is minimized or not in the foreground.

## In-game time

The launcher samples the game's 32-bit float timer at `0x00704CDC` every 10 ms. The overlay displays it at the bottom-left of the game window as `IGT: MM:SS.fff`, with the raw value interpreted as seconds. The overlay is click-through and does not take focus from the game.

## Hotkeys

Default bindings are **§** for mission restart and **F10** for a memory dump. On a German keyboard, § is entered with **Shift+3**. Click a hotkey field in the launcher and press a key or a Ctrl/Alt/Shift combination to change it. Press **Escape** to cancel; duplicate bindings are rejected.

Bindings are checked while Rogue Squadron is the foreground application. They are not registered as system-wide shortcuts. Hotkey settings are saved in:

```text
%LOCALAPPDATA%\Rogue Squadron Direct Launcher\hotkeys.ini
```

### Mission restart

Restart is enabled for the 32-bit `1.01.00` executable layout recognized by the launcher. Pressing its hotkey requests a mission reload and restores the life count to three during the reload. It writes mission-state and life-count data values at `0x00704940`, `0x00704944`, and `0x00704D28` in the running game process.

### Memory dump

The dump hotkey captures a Windows minidump containing the game's full user-mode process memory, thread information, handles, unloaded modules, and memory-map information. The launcher and IGT overlay report when capture starts, its progress, and completion. Files are saved under:

```text
%LOCALAPPDATA%\Rogue Squadron Direct Launcher\Dumps
```

Each capture includes a `.dmp` file and a `.txt` note with capture time, process ID, executable path, and reported version. Dumps can be large and contain data held in the game process; review them as private data before sharing. They remain on the local computer unless the user moves or shares them.

## Build from source

Requirements: Windows PowerShell and the .NET Framework C# compiler (`csc.exe`) available in the standard Windows .NET Framework directory. No external NuGet packages are needed.

From the repository folder, run:

```powershell
.\build.ps1
```

The script compiles the checked-in C# files as an optimized 32-bit Windows GUI application and writes `RogueSquadronDirectLauncher.exe` beside the source. The included GitHub Actions workflow runs the same build on Windows for pushes, pull requests, and manual runs.

## Game files and license

The launcher starts the game's own executable and uses the game's normal profile and save behavior. It does not patch, replace, copy, or delete game files; inject a DLL; write executable instructions; or change memory-page protections. Mission restart intentionally writes only mission-state and life-count data in the live process. The IGT overlay and memory dump read process memory.

The repository includes no game executable, game assets, save files, Cheat Engine table, or user-generated dumps. Rogue Squadron and its game content remain the property of their respective rights holders. This independent utility is not affiliated with or endorsed by them.

Launcher source is licensed under the MIT License in [LICENSE](LICENSE). That license covers the launcher source only; it does not apply to the game or other third-party content.
