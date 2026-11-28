Common problems and how to fix them. If yours isn't here, [open an issue](https://github.com/Sixdd6/grid-launcher/issues).

## The window is blank (Linux)

Some graphics setups don't get along with GPU rendering. Start GRID once with it turned off:

```
GRID_LAUNCHER_HW_ACCEL=never grid-launcher
```

Then turn off **Settings › Appearance › Hardware acceleration** so it stays off.

## My Flatpak emulator isn't found (Linux)

GRID doesn't install or detect Flatpak emulators. It installs emulators that come as AppImages or regular programs. To use a Flatpak emulator anyway, add it by hand in **Settings › Systems**, point it at the Flatpak's launcher, and set its folders yourself.

## Xemu cloud saves don't work

Cloud saves for Xemu read the Xbox hard drive image directly, and that needs a raw image (`xbox_hdd.img`) instead of the qcow2 image Xemu ships with. Games run fine either way; only cloud saves need the raw image.

Convert it once:

```
qemu-img convert -O raw xbox_hdd.qcow2 xbox_hdd.img
```

Put `xbox_hdd.img` next to your other Xemu BIOS files. When both images are there, GRID uses the `.img`.

Do the conversion on an ext4, NTFS or APFS drive. There the raw file only takes the space it actually uses. On exFAT or FAT32 it takes its full size, about 8 GB.

## I used the old Python version of GRID

The first time GRID starts with no settings of its own, it looks for the old version's `~/.grid-launcher/config.json` and imports its settings, emulators and installed games once. A message tells you what it imported.

Passwords and tokens are not imported. Sign in to RomM again, and to RetroAchievements if you used it.
