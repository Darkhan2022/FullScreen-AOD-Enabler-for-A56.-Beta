# AOD FullScreen Enabler — Galaxy A56 (One UI 9)

Tested on SM-A566B, One UI 9

A KernelSU / Magisk module that enables the **Full Screen AOD wallpaper** on the Samsung Galaxy A56 5G and adds a **smooth transition into AOD** (no black screen between turning the screen off and AOD appearing).

## What it does

The module overlays the system `floating_feature.xml` and changes two values:

| Feature | Value | Purpose |
|---|---|---|
| `SEC_FLOATING_FEATURE_LCD_CONFIG_AOD_FULLSCREEN` | `1` | Unlocks the full screen AOD wallpaper option in Settings |
| `SEC_FLOATING_FEATURE_FRAMEWORK_CONFIG_AOD_ITEM` | existing value + `,clocktransition` | Enables the clock transition, so the screen goes into AOD smoothly |

Everything else in the file stays untouched. Automatic AOD brightness keeps working.

## Requirements

- Samsung Galaxy A56 5G on One UI 9 (the installer checks for One UI 6.1+ and a Samsung device)
- Root: KernelSU or Magisk
- **One** metamodule for mounting files, either:
  - [Magic Mount](https://github.com/KernelSU-Modules-Repo/magic_mount_rs/releases/), or
  - [meta-overlayfs](https://github.com/KernelSU-Modules-Repo/meta-overlayfs/releases/)

> Without a working metamodule the module installs but the system never sees the patched file.
> Do not use "Overlayfs RW" if it reports *"This device does not support overlay RW"*.

## Installation

1. Install Magic Mount (or meta-overlayfs) and remove other mounting modules such as Overlayfs RW.
2. Install the module zip in KernelSU / Magisk → Modules.
3. **Fully reboot** the phone. A soft restart is not enough: mounts are applied only on a full boot.
4. Open **Settings → Lock screen and AOD → Always On Display** and pick the full screen wallpaper.

## Verify it is applied

In Termux (with root):

```sh
su -c "grep -H -E 'AOD_ITEM|AOD_FULLSCREEN' /system/etc/floating_feature.xml"
```

Expected:

```
<SEC_FLOATING_FEATURE_FRAMEWORK_CONFIG_AOD_ITEM>aodversion=7,clocktransition</SEC_FLOATING_FEATURE_FRAMEWORK_CONFIG_AOD_ITEM>
<SEC_FLOATING_FEATURE_LCD_CONFIG_AOD_FULLSCREEN>1</SEC_FLOATING_FEATURE_LCD_CONFIG_AOD_FULLSCREEN>
```

If you still see `aodversion=7` without `clocktransition`, or `AOD_FULLSCREEN` is `0`, the patched file is not mounted. See Troubleshooting.

## Troubleshooting

**The full screen AOD option is missing in Settings**
The system is reading the stock file. Run the command above. Make sure exactly one metamodule is installed, the module is enabled, and you did a full reboot.

**The module is enabled but nothing changes**
Check that the module folder `/data/adb/modules/fullaodenable_a56_ou9/system/etc/floating_feature.xml` contains the patched values. If it does but `/system/etc/floating_feature.xml` does not, the mounting layer is the problem, not the module.

**After a firmware update it stopped working**
The update replaces `floating_feature.xml`. Reinstall the module and reboot.

## Uninstall

Remove the module in KernelSU / Magisk and reboot. The stock values return.

## Disclaimer

Full screen AOD on non-LTPO panels may use more battery than the standard black AOD. Use at your own risk; the author is not responsible for any damage to your device.

## Credits

- Original module: **GueRapii** and **Gustavoppw** (@randommodules)
- The `clocktransition` idea comes from the "Smooth A-Series Fullscreen AOD" module
