# Omarchy Kraken

An Omarchy bar widget for NZXT Kraken Z (Z53, Z63, Z73) and Kraken 2023 Elite coolers, built on
[liquidctl](https://github.com/liquidctl/liquidctl).

- Fan icon in the bar. Click it for live liquid, CPU and GPU temperatures and fan speeds.
- Cooling profiles: Silent, Auto, Performance.
- Change the image or GIF on the cooler's display, go back to the temperature readout, or
  show live CPU, GPU and liquid temperatures.
  Subject to [Kraken 2023 Elite firmware limits](#kraken-2023-elite-lcd-firmware).
- Saved settings are reapplied at login and after resume.

| Custom image | System info |
| --- | --- |
| <img src="docs/kraken-panel.gif" width="390" alt="Kraken panel with live sensors, cooling profiles, and an animated GIF preview"> | <img src="docs/kraken-system-info.gif" width="390" alt="System info LCD preview with a rising CPU temperature and a gauge that fills under load"> |

## Install

Install the dependencies:

```bash
sudo pacman -S liquidctl python-pillow
```

Then open the Omarchy menu, go to **Setup > Plugins > Add Plugin**, and enter:

```
https://github.com/k61n/omarchy-kraken.git
```

Or from a terminal:

```bash
omarchy plugin add https://github.com/k61n/omarchy-kraken.git --enable
```

> [!WARNING]
> Enabling the plugin applies its saved settings straight away, replacing the cooler's
> current curve and display. On a new install, that's the Auto profile and the temperature
> display. Removing the plugin doesn't bring the previous curve back.

Update with `omarchy plugin update k61n.kraken`, then run `omarchy restart shell`.

## Remove

Use **Remove Plugin** in the menu, or `omarchy plugin remove k61n.kraken`. The cooler keeps
its current curve until power-off and its display keeps the current image, and saved settings
and image copies stay in `~/.local/state/omarchy-kraken`.

To remove everything, reset the display first:

```bash
liquidctl --match "Kraken" set lcd screen liquid
omarchy plugin remove k61n.kraken
rm -rf ~/.local/state/omarchy-kraken
rm -f "$XDG_RUNTIME_DIR/omarchy-kraken-restored"
```

## Development

Replace the installed copy with a link to your checkout. Saving a file reloads the plugin;
if a change doesn't apply, run `omarchy restart shell`.

```bash
ln -sfn "$PWD" ~/.config/omarchy/plugins/k61n.kraken
omarchy plugin validate "$PWD"
```

## Profiles

Curves live in `profiles.json` as `[liquid °C, duty %]` points. The cooler's firmware
runs the curve itself, so no daemon has to keep polling. Curves follow **liquid**
temperature, not CPU temperature, so they react gradually to load. Above 59 °C
liquidctl forces 100%. After editing a curve, reapply it with `bin/krakenctl restore`.

## Command line

```bash
bin/krakenctl status                # sensors and saved settings as JSON
bin/krakenctl profile silent        # silent | auto | performance
bin/krakenctl screen pick           # open the file chooser
bin/krakenctl screen set ~/cat.gif
bin/krakenctl screen liquid
bin/krakenctl screen info           # live CPU/GPU/liquid temperatures
bin/krakenctl restore
```

## System info screen

The firmware can only draw liquid temperature itself, so **System info** is drawn by
`krakenctl` and uploaded to the display as a one-frame GIF (about 13 KB; a static image would
take 1.6 MB of the LCD's 24 MB, and liquidctl wipes the memory, flashing the liquid screen,
once it fills up). The background service checks every 2 s and uploads only when a shown
value changes: within 10 s for a change of 2 °C or more, every 5 minutes at most for 1 °C
wobble, and on the next poll when a theme switch changes the Omarchy logo's accent.
Updates are kept sparse because the display blinks briefly on every upload while it
switches images, and because it isn't documented whether the cooler keeps uploads in RAM
or flash. The `INFO_*` constants in `bin/krakenctl` tune this.

`INFO_LAYOUT` picks the design: `gauge` (default) shows a large CPU temperature, `omarchy`
draws the Omarchy logo mark with the CPU temperature inside, in the current theme's accent
colour (it follows theme changes within seconds). Both have a ring around the edge
that fills and changes colour with CPU temperature.

## Notes

- Images are center-cropped to the display (320×320 on the Kraken Z, 640×640 on the
  Kraken 2023 Elite) and copied to `~/.local/state/omarchy-kraken/images`,
  so restores keep working if the original file moves. GIFs can be up to 24 MB after resizing.
- Settings are applied through liquidctl's `--direct-access`, because the kernel
  driver's hwmon files are only writable by root. Sensors are read from hwmon, except
  NVIDIA GPU temperature, which comes from `nvidia-smi`.
- Settings are restored by a background service inside the Omarchy shell, so they come
  back after you log in. Until then, the cooler uses whatever it last had or its firmware
  default.
- Fan and pump percentages are of rated top speed: 2800 rpm for the pump and 2000 rpm for
  the fan. The cooler can't report its fan type, so with a Z63, a Kraken 2023 Elite or non-stock fans,
  change `FAN_MAX_RPM` in `bin/krakenctl`.

## Kraken 2023 Elite LCD firmware

On Kraken 2023 Elite units with firmware 2.x, GIF uploads are unsupported by
liquidctl. Static images may also fail to upload or revert to the default screen.
Liquidctl 1.16.0 uses the legacy static-image upload protocol for the Elite
(USB ID `1e71:300c`). Its firmware 2.x static-image upload path is limited to the
standard Kraken 2023 (`1e71:300e`). See the
[liquidctl LCD guide](https://github.com/liquidctl/liquidctl/blob/main/docs/kraken-x3-z3-guide.md#the-lcd-screen-only-z-2023-2024-models),
[1.16.0 driver](https://github.com/liquidctl/liquidctl/blob/v1.16.0/liquidctl/driver/kraken3.py),
and [upstream firmware issue](https://github.com/liquidctl/liquidctl/issues/631).

Use `bin/krakenctl screen liquid` to switch back to the cooler's built-in liquid
temperature display and save that mode for login and resume.
