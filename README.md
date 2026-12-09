# betterpixdecor

![betterpixdecor rounded borders on frameless CSD and SSD windows](docs/screenshot.png)

An enhanced fork of [soreau/pixdecor](https://github.com/soreau/pixdecor) for **Wayfire 0.11** — a drop-in replacement that fixes rounded-corner border clipping, shadow clipping, and adds an **`always_border`** option so frameless CSD windows (Firefox, Chromium, Electron, GTK4) get crisp continuous rounded borders and centered shadows without forcing server-side titlebars.

## What's Improved Over Upstream `pixdecor`

- **Continuous anti-aliased SDF rounded borders** (`src/rounded-border.hpp`): Draws the window border *after* rounded-corner clipping at native output scale (`data.target.scale`), eliminating clipped corners, blurry HiDPI fonts, and white corner wedges over light backgrounds.
- **Centered, unclipped shadows**: Overrides `get_bounding_box()` with `double` precision anchored to `toplevel->get_geometry()`, fixing shifted/clipped bottom-right shadows on CSD and Electron windows.
- **`always_border` option**: New toggle in Wayfire Config Manager (**Effects → Pix Decoration → Always draw rounded borders**) that draws rounded borders and shadows around CSD windows even when `titlebar = never` and `always_decorate = none`, while filtering out hidden/tiny helper surfaces.
- **100% drop-in compatible**: Uses the same `pixdecor` plugin name and `[pixdecor]` config section in `wayfire.ini`.

## Installing

Set `--prefix` to the same prefix as your Wayfire installation (typically `/usr`).

```bash
git clone https://github.com/mparella/betterpixdecor.git
cd betterpixdecor
meson setup build --prefix=/usr
ninja -C build
sudo ninja -C build install
```

Restart Wayfire so it loads the updated plugin and `pixdecor.xml` metadata.

## Running

Disable other decorator plugins (`decoration`) and enable `pixdecor` in the `[core]` section of `wayfire.ini`.

Example frameless rounded-border setup in `~/.config/wayfire.ini`:

```ini
[pixdecor]
always_border = true
always_decorate = none
titlebar = never
overlay_engine = rounded_corners
rounded_corner_radius = 10
border_size = 1
fg_color = \#0090E1FF
bg_color = \#FFFFFFFF
shadow_radius = 4
```

## License

MIT — see [LICENSE](LICENSE). Originally created by Scott Moreau, Ilia Bozhinov, and Andrew Pliatsikas.
