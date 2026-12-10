# Native Soft Light Glass / Advanced Textures on POCO X7 Pro

Research notes on enabling native HyperOS visual effects on POCO X7 Pro Global.

> **Tested configuration:** POCO X7 Pro, Global HyperOS `4.0.2.0.XOJ MIXM.D02`.

## Overview

The experiment enabled native HyperOS effects related to background blur and material/glass-style interface rendering. This is a system feature, not a third-party theme or an imitation overlay.

## Confirmed commands

The initial setup used Termux with temporary root access through KernelSU.

The following commands were confirmed in the shell history:

```sh
su -c 'setprop persist.sys.background_blur_supported true'
su -c 'settings put secure background_blur_enable 1'
su -c 'settings put secure material_style 1'
```

They:
1. Enable the system background-blur support property.
2. Enable background blur in Secure settings.
3. Set the material style value.

## Other observed system values

The following values were observed and checked before and after reboot:

- `persist.sys.advanced_visual_release=4`
- `persist.sys.bionic_material_supported=true`
- `ro.surface_flinger.supports_background_blur=1`

The original setter commands for the first two properties could not be recovered from the command history. They are documented as observed values, **not** as verified activation commands.

## Result after reboot

- The visual effect remained active.
- The checked system values retained their values.
- KernelSU root access was no longer available after reboot, but the effect continued to work.

## Compatibility

Confirmed only on POCO X7 Pro with Global HyperOS `4.0.2.0.XOJ MIXM.D02`.

Other firmware versions and Redmi Turbo 4 have not been tested or confirmed.

## Disclaimer

Use at your own risk. Record original setting values before making changes. Temporary root access does not guarantee that the same procedure will work on another device or firmware build.

No separate installation package is required.

## Screenshots

Screenshots documenting the result will be added to the `screenshots/` directory when available.

## Russian version

See [README_RU.md](README_RU.md).
