# Sailfish OS for the Moto G82 5G (rhodep): releases

Images are on the [Releases](https://github.com/sailfish-rhodep/releases/releases) page. Names follow
`SailfishOS-<version>-<alpha|beta|rc|stable>-<n>-rhodep-<yyyymmdd>`, for example `SailfishOS-5.1.0.11-alpha-1-rhodep-20261221`.

> [!IMPORTANT]
> **Slot A only.** Sailfish OS mounts the LineageOS `system` and `vendor` of **slot A** and boots from `boot_a`.
> Installed in slot B it does not boot. Check with `fastboot getvar current-slot` before and after installing LineageOS.

> [!WARNING]
> **Alpha:** expect missing features and bugs. Installing wipes the phone. Back up first.

## What works

| Works | Partly | Does not work yet |
|---|---|---|
| UI, touch, audio, microphone in calls, camera, calls on 2G/3G, SIM, Wi-Fi, ambient light sensor, charging | — | USB data (fix in this build, untested), proximity sensor, VoLTE, fingerprint |

Not tested yet: mobile data, Bluetooth, GPS, vibration. Android apps (Jolla AppSupport) are not part of community ports.

## Requirements

- Moto G82 5G (`rhodep`) with an **unlocked bootloader**.
- [Android platform tools](https://developer.android.com/tools/releases/platform-tools) (`adb`, `fastboot`), a recent version.
- Everything else comes with each release:

| Asset | Use |
|---|---|
| `lineage-22.2-20251005-nightly-rhodep-signed.zip` | The LineageOS 22.2 build the release is based on (unmodified, signed by LineageOS) |
| `lineage-boot.img` | LineageOS recovery: to install LineageOS, and for fastbootd when flashing Sailfish OS |
| `lineage-vendor_boot.img`, `lineage-dtbo.img` | To install LineageOS |
| `hybris-boot.img`, `dtbo.img`, `sailfish-userdata.img001` | Sailfish OS |
| `SHA256SUMS` | Checksums of all of the above |

The LineageOS images come from `payload.bin` in that zip. LineageOS no longer hosts 22.2 for rhodep; the
[LineageOS build archive](https://lineage-archive.timschumi.net/) keeps it too
(SHA256 `2f13d74260add9b6627567feb9a30876253c99a653527709c42ef1c9316af26a`).

## Install

Sailfish OS uses the `vendor` and `system` of LineageOS 22.2, so LineageOS must be installed **in slot A** first, and Sailfish OS
goes to `boot_a`, `dtbo_a` and `userdata`. Nothing of this works from slot B.

**1. LineageOS 22.2 in slot A.** Sideload installs to the other slot, so start from slot B:

```
fastboot --set-active=b
fastboot reboot bootloader
fastboot flash dtbo lineage-dtbo.img
fastboot flash vendor_boot lineage-vendor_boot.img
fastboot flash boot lineage-boot.img
fastboot reboot recovery
```

In the LineageOS recovery: *Factory reset → Format data*, then *Apply update → Apply from ADB*:

```
adb sideload lineage-22.2-20251005-nightly-rhodep-signed.zip
```

Then *Advanced → Reboot to bootloader* and check that `fastboot getvar current-slot` says **`a`**. If it says `b`, do not go on:
boot the recovery again (`fastboot reboot recovery`) and sideload once more, which installs to slot A. Boot LineageOS once to
check it works.

**2. Sailfish OS**, with `hybris-boot.img`, `dtbo.img`, `sailfish-userdata.img001` and `lineage-boot.img` from the release.
The Motorola bootloader refuses to flash `userdata`; fastbootd (in the LineageOS recovery)
accepts it:

```
fastboot getvar current-slot
fastboot flash boot_a lineage-boot.img
fastboot reboot fastboot
fastboot getvar is-userspace
fastboot flash userdata sailfish-userdata.img001
fastboot reboot bootloader
fastboot flash dtbo_a dtbo.img
fastboot flash boot_a hybris-boot.img
fastboot reboot
```

`current-slot` must say `a` and `is-userspace` must say `yes`. The first boot takes several minutes and ends in the setup
wizard. **Do not enable encryption** in the wizard: this layout does not support it.

## If something goes wrong

- **Back in the bootloader after some boots:** the bootloader switched to slot B because boots were not marked successful.
  Run `fastboot --set-active=a` and reboot.
- **Back to LineageOS:** flash `lineage-boot.img` to `boot_a` and `lineage-dtbo.img` to `dtbo_a`, boot to recovery and *Format data*.
- **Logs:** with `lineage-boot.img` in `boot_a`, boot to recovery, then

  ```
  adb shell "mkdir -p /mnt/ud && mount -t ext4 /dev/block/bootdevice/by-name/userdata /mnt/ud"
  adb pull /mnt/ud/.stowaways/sailfishos/var/log/journal journal
  ```

  and attach the folder to an issue.

## Not affiliated with Jolla

This is a community port. Jolla does not support it; report problems here.
