# ESPHome

## Devices

| Device | What it does |
|--------|--------------|
| [heating-pump](devices/heating-pump/) | Grundfos ALPHA1 PWM speed control + 2x DHT22 (rack, pump). Config not written yet |

Add a row here for every new device.

Each device lives in `esphome/devices/<name>/`:

| File | Content |
|------|---------|
| `<name>.yaml` | ESPHome config (firmware source) |
| `README.md` | purpose, location, board, power, pinout, BOM, notes |
| `schematic.py` | optional hand-placed schematic (rails, ground symbols, boxes with pins), stdlib Python -> `schematic.svg` via `make generate`. Example: [heating-pump](devices/heating-pump/) |
| `photos/` | photos of the actual build (strip EXIF GPS!). The newest one is the first image in the device README |
| `components/` | optional custom C++ components |

Shared config is in `esphome/common/` and included with `packages:`.

## New device

1. Create `esphome/devices/my-device/my-device.yaml` (folder and file name must match, CI and
   `make esphome-* DEVICE=` rely on it):

   ```yaml
   substitutions:
     name: my-device
     friendly_name: My device

   packages:
     base: !include ../../common/base.yaml   # wifi, api, ota, logger, wifi signal, uptime

   esp32:              # or esp8266:
     board: esp32dev   #      board: esp12e
   ```

2. Write its `README.md` (use [heating-pump](devices/heating-pump/) as the example) and add a row
   to the table above.
3. `make esphome-config DEVICE=my-device`, then flash it once over USB (below).

## First flash

USB is needed once; after that OTA works (`make esphome-run DEVICE=<name>`).
Pass the serial port to Docker (your user must be in `dialout`):

```bash
docker run --rm -it --device /dev/ttyUSB0 -v "$PWD/esphome":/config ghcr.io/esphome/esphome:stable \
  run devices/<name>/<name>.yaml --device /dev/ttyUSB0
```

Or compile with `make esphome-compile DEVICE=<name>` and flash the `.bin` from https://web.esphome.io.
If the device has its own power supply, disconnect it before plugging in USB.

## Secrets

`esphome/secrets.yaml` (git-ignored) holds WiFi credentials and keys;
`esphome/secrets.example.yaml` documents the keys. `esphome/common/secrets.yaml` is a symlink to it,
because ESPHome resolves `!secret` relative to the file that uses it.

CI runs `esphome config` on every device folder that has a `<name>.yaml`, with
`secrets.example.yaml` as the secrets. So when you add a key to `secrets.yaml`, add it to
`secrets.example.yaml` too, with a dummy value.

## Gotchas

- ESPHome runs in Docker as root, so the `.esphome/` build folders are owned by root. Delete them
  through a container:

  ```bash
  docker run --rm -v "$PWD/esphome":/config --entrypoint rm ghcr.io/esphome/esphome:stable \
    -rf /config/devices/<name>/.esphome
  ```

- ESPHome 2026.x logs sensor states only at `VERBOSE`. To see a value in the default log, log it
  yourself (`on_value` + `logger.log`).

## Bigger projects

For custom PCBs or anything more than a few wires, use KiCad (text-based files, git-friendly)
in a `hardware/` subfolder of the device and export the schematic to PDF/SVG.
