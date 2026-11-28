TV mode is GRID's full-screen view for playing on a TV from the couch. You can do everything in it that you can do on the desktop, all with a game controller.

## Opening and closing TV mode

- Click the **TV** button in the top bar, or start GRID with `grid-launcher --tv`.
- To go back, open the **Menu** (Start button) and choose **Switch to desktop mode**. You'll also find it in **Settings › TV mode**.
- GRID always starts in desktop mode unless you start it with `--tv`.

## Controllers

- Xbox, PlayStation, Nintendo and 8BitDo controllers all work, and you can connect more than one.
- Each controller remembers its own button layout (Xbox style or Nintendo style).
- The on-screen button hints follow the controller you used last. To pick a set yourself, go to **Settings › TV mode › Button prompts**.
- While a game is running, GRID ignores the controller so the game gets it.
- A keyboard and mouse work too.

## My controller isn't detected (Linux)

GRID reads controllers from `/dev/input`. Desktop Linux distributions normally let you use those devices already. If yours doesn't, see "TV mode" in [BUILD.md](https://github.com/Sixdd6/grid-launcher/blob/main/BUILD.md) for the permissions to set.
