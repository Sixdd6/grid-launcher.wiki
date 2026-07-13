
> <!> Update: RPCS3 now supports booting PS3 ISO games directly, however this is not yet covered/tested by GRID Launcher and may work fine, not work at all, or eat your cat. I really can't stress enough that I just haven't had time to go get a ps3 iso image and test yet.

## Game Archives

RPCS3 archive support requires PS3 content to be installed to specific paths depending on whether the game is a disc dump or a digital copy. GRID Launcher auto-detects the archive layout and routes files accordingly but the archive itself must be structured correctly.

### Disc Dump

Wrap the dump in a game-ID folder containing `PS3_DISC.SFB` and the 'PS3_GAME' directory. This is the preferred structure for disc-based games and routes the install to RPCS3's `/games/` directory:

```
BLUS30336/
├── PS3_GAME/
│   ├── PARAM.SFO
│   ├── USRDIR/
│   │   └── EBOOT.BIN
│   └── ...
└── PS3_DISC.SFB
```

### Digital / PSN Title

Wrap the content in a game-ID folder containing the 'PS3_GAME' directory. Routes to `dev_hdd0/game/`:

```
BLUS30336/
└── PS3_GAME/
    ├── PARAM.SFO
    ├── USRDIR/
    │   └── EBOOT.BIN
    └── ...
```

### Bare Disc Dump (No Wrapper)

If the archive contains `PS3_GAME/` at the root with no game-ID folder, grid-launcher will attempt to read the title ID from `PARAM.SFO` and synthesize the correct install path automatically:

```
PS3_GAME/
├── PARAM.SFO
├── USRDIR/
│   └── EBOOT.BIN
└── ...
```

### Nested dev_hdd0 Layout

Full `dev_hdd0` trees are also supported and are merged directly into the active RPCS3 data root. Trophy directories (`NPWR#####`) are automatically linked to the correct trophy path:

```
dev_hdd0/
├── game/
│   └── BLUS30336/
│       └── PS3_GAME/
└── home/
    └── 00000001/
        └── trophy/
            └── NPWR00001/
```

### ISO / Disc Image

`.iso` files are extracted automatically via 7-Zip before classification. The extracted layout is then classified using the rules above.

### Notes

- Game ID directories must match the pattern `XXXX#####` (four uppercase letters followed by five digits), e.g. `BLUS30336`.
- The presence of `PS3_DISC.SFB` determines whether the install targets the `/games/` VFS path (disc) or `dev_hdd0/game/` (digital).
