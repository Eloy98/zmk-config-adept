# zmk-config-adept
ZMK config for 3-pin modded Ploopy Adept BLE

Functions:
- ZMK studio
- scroll layer
- cursor acceleration
- optimal report rate (125hz)

## Nape Console

The firmware enables ZMK Studio with locking turned off (`CONFIG_ZMK_STUDIO_LOCKING=n`), so the keymap
can be edited from [Nape Console](https://github.com/menbou0202/nape-console) over USB without an unlock key.
Console recognises the device by its name ("Kai Adept"), or open it with `?device=adept`.

Key positions, as shown in Console (numbers 1-6) and in the keymap:

| Position | Console | Key |
|----------|---------|-----|
| 0 | 1 | top, far left (tall) |
| 1 | 2 | top, second from left |
| 2 | 3 | top, second from right |
| 3 | 4 | top, far right (tall) |
| 4 | 5 | bottom left |
| 5 | 6 | bottom right |

This order comes from `matrix_transform` in `boards/shields/adept/adept.dtsi`. If you change it, update
`ADEPT_PROFILE` in Console's `src/devices/profile.ts` to match.

### Firmware base

The build uses the same pinned ZMK fork and PMW3610 driver as [zmk-for-nape](https://github.com/Eloy98/zmk-for-nape)
(`config/west.yml`), built with `CONFIG_NAPE_RUNTIME_COMBOS=y` and the larger Studio RPC stack/buffers
(`build.yaml`). That adds the runtime settings Console uses:

- **CPI**: common value plus a per-layer override (Console: left panel "Trackball DPI" and the
  "Runtime settings" button). Changes apply on the next ball movement; use Console's Save to keep them
  after power-off. The default is the `cpi` value in `boards/shields/adept/pmw3610.dtsi`.
- **Hold-Tap timing** for `&lt`, `&mt` and `&ht`.

The driver (`zmk-pmw3610-driver-nape`) rotates the pointer in 45 degree steps on layers 1-7, which is what
Nape's orientation layers use. Adept has no orientation, so `pmw3610.dtsi` lists layers 1-7 in
`scroll-layers`; the driver then keeps the pointer unrotated on every layer.

Console's combo panel is not enabled for Adept yet. The static combos in `adept.keymap` still work.
