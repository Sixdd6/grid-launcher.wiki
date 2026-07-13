This table shows emulators that are currently supported for auto-install and auto-setup. Emulators not listed here can still be used but will require manual setup in the Emulators section of the launcher.

| Emulator | Platforms |
|----------|-----------|
| RetroArch | Multi-system |
| DuckStation | PlayStation 1 |
| PCSX2 | PlayStation 2 |
| RPCS3 | PlayStation 3 |
| ShadPS4 | PlayStation 4 |
| PPSSPP | PlayStation Portable (PSP) |
| Vita3k | Playstation Vita |
| Dolphin | GameCube, Wii, Tri-Force (Tri-Force untested) |
| Cemu | Wii U — see note below |
| Azahar | Nintendo 3DS |
| Eden | Nintendo Switch |
| Pico-8 | Pico-8 |
| Xemu | Xbox (Original) |
| Xenia / Xenia Canary | Xbox 360 |
| MAME | Arcade |
| FBNeo | Arcade |
| Redream | Sega Dreamcast, Sega Naomi |

## Cloud Sync Notes
- Game Details now displays `Manage Saves` or `Emulator Saves`, `Manage States` depending on the active emulator capabilities.
- Shared-save emulators such as Xemu and Redream surface emulator-wide storage, be warned that actions with these saves can affect all games using the same shared media. I know this can work better, I'll figure it out eventually.

## Caveats

> **Cemu on Windows** does not reliably respect window priorities in fullscreen mode and will conflict with the GRID Launcher pause menu. The recommended workaround on Windows is to run the emulator in windowed mode, GRID Launcher will maximize the window automatically which can then be made borderless with [Borderless Gaming](https://github.com/Codeusa/Borderless-Gaming) - add Cemu as a profile and it will automatically hide the window frame on launch. A thin menubar will remain visible at the top of the Cemu window, but the pause menu will otherwise function correctly to allow easily exiting the emulator (without needing a mouse/keyboard). I am still searching for a proper fullscreen solution but this works fairly well for now. As an alternative you can tell GRID Launcher to ignore the guide button for Cemu in the emulator settings menu.
