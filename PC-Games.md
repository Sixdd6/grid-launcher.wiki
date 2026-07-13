### Disclaimer !
This is intended for legally obtained DRM-free games only, we do not support or condone piracy. Developers work hard to make games for us to enjoy so the least we can do is reward them for their efforts.

---

Windows PC games are supported by archiving the installed files of DRM-free games and uploading the archive to RomM under the 'win' rom directory or another directory set as a platform variant in the RomM WebUI (GRID recognizes any platform beginning with "windows" such as "Windows 9x" or "Windows - Source Ports"). When installing, the files are extracted to a folder based on the game name.

Linux support for Windows games requires installing a compatibility tool from the emulators tab. You can also install GE Proton or Proton Cachy OS externally and GRID will attempt to auto detect the install location on startup. After installing a compat tool select the radial button to set it as default, launching a windows game on linux will select this default tool and can also be overwritten per-game by clicking the config button on the game details page.

> <!> You are responsible for what you do with this, don't come complain to me if you use this to install an illegally hacked copy of a game and it installs a rootkit on your pc.

## Cloud Sync Notes
- Game Details now displays `Manage Saves` or `Emulator Saves`, `Manage States` depending on the active emulator capabilities.
- Shared-save emulators such as Xemu and Redream surface emulator-wide storage, be warned that actions with these saves can affect all games using the same shared media. I know this can work better, I'll figure it out eventually.
- Native Windows games use PCGamingWiki to attempt to automatically discover save locations. A Browse button allows manual path additions when automatic lookup fails. Multiple directories/files can be selected from the game details page in Desktop Mode. All configured directories/files are bundled into a single versioned archive per session.

## Save Archive Format

GRID Launcher uploads game saves to RomM as zip archives. The archive layout depends on the emulator or game.

## Emulator Saves (single file or folder)

Emulator saves are uploaded as a flat zip of the relevant save files, preserving relative paths from within the emulator's save directory. The `emulator` field on the server record identifies which emulator produced the save, allowing correct routing on restore.

### Native Windows Saves (`emulator: native_multi_dir`)

Native game saves bundle all configured save directories into one archive per game session. The following is an example:

```
_grid_launcher_dirs.json       ← directory manifest
0/saves/game.sav          ← files from directory 0, relative to that directory root
0/profile.dat
1/settings.ini            ← files from directory 1, relative to that directory root
1/keybindings.cfg
```

**`_grid_launcher_dirs.json`** maps integer index strings to the raw (unexpanded) Windows path for each directory:

```json
{
    "0": "%APPDATA%\\Stardew Valley",
    "1": "%LOCALAPPDATA%\\StardewValley"
}
```

Paths use `%ENVVAR%` tokens rather than absolute paths so archives are portable across user accounts and machines.

On restore, each `N/` prefix is decoded via the manifest, env vars are expanded, and files are written back to the correct directory. The `emulator` field on the server record is set to `native_multi_dir` to identify this format.

