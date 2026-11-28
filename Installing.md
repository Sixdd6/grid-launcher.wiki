Downloads are on the [Releases page](https://github.com/Sixdd6/grid-launcher/releases). Each release has a file for each system.

## Windows

Download `grid-launcher-<version>-windows-x86_64-setup.exe` and run it. It installs GRID for your user account, so you don't need administrator rights. If your PC is missing Microsoft's WebView2, the installer downloads it for you.

## Linux

| Your system | File | Install command |
|---|---|---|
| Ubuntu, Debian and distributions based on them | `grid-launcher_<version>_amd64.deb` | `sudo apt install ./grid-launcher_<version>_amd64.deb` |
| Fedora and distributions based on it | `grid-launcher-<version>-1.x86_64.rpm` | `sudo dnf install ./grid-launcher-<version>-1.x86_64.rpm` |
| openSUSE | `grid-launcher-<version>-1.x86_64.rpm` | `sudo zypper install ./grid-launcher-<version>-1.x86_64.rpm` |
| Any other distribution | `grid-launcher-<version>-x86_64.AppImage` | Make the file executable, then run it |

The `.deb` and `.rpm` packages use your system's own web engine (WebKitGTK). The AppImage brings everything it needs with it.

## Updates

GRID never downloads or installs updates by itself. When a new version is out, it shows a banner, and you install the new version the same way you installed the first one.

The AppImage can also be updated in place with [AppImageUpdate](https://github.com/AppImage/AppImageUpdate).

## Where GRID keeps its files

- **Your library folder** (chosen on the welcome screen, `~/Games/GRID` by default) holds your games, emulators and saves.
- **GRID's settings** live in your system's config folder: `config.toml`, the `grid-launcher.db` list of installed games, and a cache of cover art.
- **Passwords and tokens** live in your system's keyring (Secret Service on Linux, Credential Manager on Windows). GRID never writes them to a file or a log.
