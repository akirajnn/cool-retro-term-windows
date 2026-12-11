# cool-retro-term (Windows Port)

|> Default Amber|C:\ IBM DOS|$ Default Green|
|---|---|---|
|![Default Amber Cool Retro Term](https://user-images.githubusercontent.com/121322/32070717-16708784-ba42-11e7-8572-a8fcc10d7f7d.gif)|![IBM DOS](https://user-images.githubusercontent.com/121322/32070716-16567e5c-ba42-11e7-9e64-ba96dfe9b64d.gif)|![Default Green Cool Retro Term](https://user-images.githubusercontent.com/121322/32070715-163a1c94-ba42-11e7-80bb-41fbf10fc634.gif)|

## Description
cool-retro-term is a terminal emulator which mimics the look and feel of the old cathode tube screens.
It has been designed to be eye-candy, customizable, and reasonably lightweight.

This is the **Windows 11 port** by [pushingpandas](https://github.com/pushingpandas), based on the original [cool-retro-term](https://github.com/Swordfish90/cool-retro-term) by Filippo Scognamiglio.

It uses the QML port of qtermwidget (Konsole) with a custom Windows ConPTY backend replacing the POSIX PTY layer.

Settings such as colors, fonts, and effects can be accessed via the **menu bar** at the top and the **right-click context menu**. Both are available on Windows.

## Download & Run

1. Download the latest `.zip` from the [Releases](https://github.com/pushingpandas/cool-retro-term-windows/releases) page
2. Extract the zip to any folder
3. Run `cool-retro-term.exe` from the extracted folder

The exe and all required Qt6 DLLs are in the same folder — no installation needed.

> **Building from source?** After building with CMake, the exe is at `build\app\cool-retro-term.exe`. See [Building on Windows](#building-on-windows) for full instructions.

## What's New in This Branch

Improvements focused on day-to-day use on Windows 11:

- **Smaller and faster to start**: Only 8 small bitmap fonts are bundled now; the large Nerd Font / vector fonts were removed and the Modern profiles use system monospace fonts instead. The exe went from about **42 MB to 1.7 MB**. See [Fonts](#fonts).
- **Fixed crash on Intel graphics**: The Modern profiles (IBM 3278 Reborn, Neon Cyan, Ghost Terminal, Plasma, Boring) crashed a few seconds after start on Intel GPUs. This was a bug in Intel's OpenGL driver (`ig9icd64.dll`, error `0xC0000409`) triggered by bloom on a flat screen (no curvature, no frame). The app now avoids that shader combination, and the picture looks the same.
- **Application icon**: The exe now has the CRT icon built in, so it shows correctly in Explorer, the taskbar, Alt+Tab and pinned shortcuts.
- **Initial terminal size setting**: *Settings → Advanced → Initial Terminal Size* opens new windows with a fixed number of columns and rows (for example 80×25 or 132×33). Windows still decides where the window opens; it is only moved if it would not fit on the screen.
- **Lower GPU usage when idle**: The screen is no longer redrawn every frame unless an animated effect is on (flickering, horizontal sync, jitter, static noise, glowing line or burn-in). The built-in profiles now have glowing line, jitter and horizontal sync turned off by default. In testing, idle GPU use dropped from about 11% to about 2% with these effects off.

> **Existing custom profiles keep their own effect values.** To get the lower GPU usage with a custom profile, set the animated effects above to 0 in *Settings → Effects*.

## Screenshots
![Image](<https://i.imgur.com/TNumkDn.png>)
![Image](<https://i.imgur.com/hfjWOM4.png>)
![Image](<https://i.imgur.com/GYRDPzJ.jpg>)

## Windows Port Details

### What was changed
- **ConPTY backend**: New `conpty.cpp`, `conptydevice.cpp`, `conptyprocess.cpp` replace POSIX PTY for terminal I/O on Windows using the Windows Pseudo Console API (ConPTY)
- **Threaded pipe I/O**: Reader/Writer threads with `ReadFile`/`WriteFile` (Windows anonymous pipes don't work with `QSocketNotifier`)
- **mmap emulation**: `win32_compat.h` provides `mmap`/`munmap`/`getpagesize` via `VirtualAlloc` for terminal history
- **OpenGL rendering**: Forces OpenGL backend since D3D11's FXC shader compiler can't handle the CRT effect shaders
- **Intel OpenGL workaround**: When bloom is on, the curved-screen shader variant is always used, because Intel's driver crashes on the flat-screen bloom variant. With zero curvature it renders identically
- **On-demand animation**: `TimeManager` only runs its `FrameAnimation` while a time-based effect is enabled, and keeps time increasing across restarts so burn-in fades correctly
- **Windows icon resource**: `app/cool-retro-term.rc` embeds `app/icons/cool-retro-term.ico` (16–256 px) into the exe
- **Shell detection**: Finds PowerShell Core (`pwsh`) > Windows PowerShell (`powershell`) > `cmd.exe`
- **Consolas fallback font**: Uses Consolas as the monospace fallback on Windows
- **Slim font bundle**: Only small bitmap fonts are compiled into the exe; high-resolution profiles use system monospace fonts (see [Fonts](#fonts))
- **Menu bar**: Always visible on Windows (File, Edit, View, Profiles, Help)
- **Shader compilation**: All 63 shader variants recompiled with HLSL 5.1 support

### Fonts
To keep the exe small and startup fast, only 8 bitmap fonts (about 2 MB) are bundled. They are used with the pixelated low-resolution rendering modes:

`APPLE_II_SCALED`, `COMMODORE_64_SCALED`, `COMMODORE_PET_SCALED`, `ATARI_400_SCALED`, `IBM_EGA_8x8`, `IBM_VGA_8x16`, `UNSCII_8_SCALED`, `UNSCII_8_THIN_SCALED`

- The large Nerd Font / vector fonts (Terminess, Iosevka, JetBrains Mono, Fira Code, Hack, Source Code Pro, IBM 3270, etc.) are no longer bundled. This reduced the exe from about 42 MB to about 1.7 MB.
- The **Modern** rasterization uses system monospace fonts (default: Consolas). Selecting Modern switches the font source to **System** automatically.
- Bundled fonts are loaded on first use, and system fonts are only scanned when the System font list is needed.
- Saved settings or custom profiles that reference a removed font fall back to `IBM_VGA_8x16` (Bundled) or Consolas (System).
- To use a removed font, install it in Windows and select it from the **System** font list.

### Requirements
- Windows 10 version 1809+ (for ConPTY API) or Windows 11
- Qt 6.8+ (MSVC 2022 build) with the `qt5compat` and `qtshadertools` modules
- Visual Studio 2022 (Build Tools or Community); VS 2019 Build Tools (MSVC 14.29) can also link against the Qt msvc2022_64 build
- CMake 3.16+

## Building on Windows

### Prerequisites
1. Install [Visual Studio 2022](https://visualstudio.microsoft.com/) (Community edition or Build Tools) with "Desktop development with C++" workload
2. Install [Qt 6.8+](https://www.qt.io/download) for MSVC 2022 64-bit
   (or: `uvx --from aqtinstall aqt install-qt windows desktop 6.8.3 win64_msvc2022_64 -m qt5compat qtshadertools -O C:\Qt`)
3. Initialize the submodule from the repository root: `git submodule update --init KDSingleApplication`

### Build
```batch
rem Open a "x64 Native Tools Command Prompt for VS 2022" or run:
call "C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
set PATH=C:\Qt\6.8.3\msvc2022_64\bin;%PATH%

cd cool-retro-term
cmake -S . -B build -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=C:\Qt\6.8.3\msvc2022_64
cmake --build build
```

Output: `build\app\cool-retro-term.exe`, `build\app\kdsingleapplication-qt6.dll` and `build\qmltermwidget\qmltermwidget.dll`.

> The CMake build regenerates the `.qsb` shaders into `app\shaders\`, which are tracked by git. Check `git status` after building.

The legacy qmake files (`cool-retro-term.pro`, `build_win.bat`) are still in the repository, but CMake is the primary build system.

### Compile Shaders
```batch
rem Edit compile_shaders.bat to set your Qt qsb.exe path, then:
compile_shaders.bat
```

### Deploy
```batch
mkdir deploy
copy build\app\cool-retro-term.exe deploy\
copy build\app\kdsingleapplication-qt6.dll deploy\
cd deploy
windeployqt cool-retro-term.exe

rem Copy QMLTermWidget plugin
mkdir qt6\qml\QMLTermWidget
copy ..\build\qmltermwidget\qmltermwidget.dll qt6\qml\QMLTermWidget\
copy ..\qmltermwidget\src\qmldir qt6\qml\QMLTermWidget\
copy ..\qmltermwidget\src\QMLTermScrollbar.qml qt6\qml\QMLTermWidget\

rem Move Qt6 DLLs to qt6/ subfolder for a clean layout
mkdir qt6
move Qt6*.dll qt6\
move D3Dcompiler_47.dll qt6\
move opengl32sw.dll qt6\
rem Also move: generic, iconengines, imageformats, networkinformation,
rem platforms, qml, qmltooling, sqldrivers, styles, tls, translations into qt6/

rem Install Qt5Compat.GraphicalEffects (download from Qt if not present)
rem Install Qt6ShaderTools.dll into qt6/
```

### Run
Launch via `cool-retro-term.bat` (sets DLL paths) or run `cool-retro-term.exe` directly if Qt6 DLLs are in PATH.

## Original Project

Based on [cool-retro-term](https://github.com/Swordfish90/cool-retro-term) by Filippo Scognamiglio.
For Linux and macOS builds, see the [original repository](https://github.com/Swordfish90/cool-retro-term).

## License
GPL v3 - see [LICENSE](LICENSE) file.

Windows port Copyright (C) 2024 pushingpandas.
Original Copyright (C) 2013-2021 Filippo Scognamiglio.

## Contact

Windows port: A. Prior — [a.prior@pushingpandas.io](mailto:a.prior@pushingpandas.io) | [pushingpandas.io](https://pushingpandas.io)
