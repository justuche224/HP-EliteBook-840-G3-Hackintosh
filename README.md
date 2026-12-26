# HP EliteBook 840 G3 Hackintosh: macOS Tahoe 26

OpenCore EFI for the HP EliteBook 840 G3 running **macOS Tahoe 26.7.5**, with **built-in sound, Bluetooth and battery status working**.

Tahoe breaks all three on this laptop. Here is the short version of what fixes them:

| Problem on Tahoe | Fix |
|---|---|
| No sound at all (Apple removed AppleHDA) | [IOAudioHDA](https://github.com/chris1111/IOAudioHDA) 2.0.0, with AppleALC **disabled** |
| Bluetooth will not turn on | BlueToolFixup **2.7.2** plus two NVRAM keys |
| Battery not detected | ECEnabler **1.0.6** |
| Boot loop after upgrading from Sequoia | Newer Lilu, WhateverGreen and VirtualSMC |

No root patches and no changes to macOS system files. SIP stays enabled.

The full story, with symptoms and how to check each fix, is in [docs/fixes-explained.md](docs/fixes-explained.md).

> [!IMPORTANT]
> The serial numbers in `EFI/OC/config.plist` are OpenCore's sample values. **Generate your own before using this EFI.** See [Before you boot](#before-you-boot).

## Hardware

| Part | This laptop |
|---|---|
| Model | HP EliteBook 840 G3 |
| CPU | Intel Core i7-6600U (Skylake) |
| Graphics | Intel HD 520, spoofed as HD 620 (`0x5916`) |
| Memory | 16 GB |
| Audio | Conexant CX20724 (`0x14f150f4`), controller `8086:9d70` |
| Wi-Fi | Intel Wireless-AC 8260 (`8086:24f3`) |
| Bluetooth | Intel, part of the same card (`8087:0a2b`) |
| Ethernet | Intel I219 |
| Camera | HP HD Camera |
| SSD | Samsung 256 GB SATA |

| Software | Version |
|---|---|
| macOS | Tahoe 26.7.5 (25G450) |
| OpenCore | 1.0.8 |
| SMBIOS | MacBookPro16,4 |

Other 840 G3 units may have a different CPU, wireless card or SSD. Check yours first.

## What works

| Feature | Status | Notes |
|---|---|---|
| Internal speakers | ✅ Works | IOAudioHDA |
| Internal microphone | ✅ Works | Tested in Google Meet |
| Bluetooth | ✅ Works | Earbuds tested for both sound and microphone |
| Camera | ✅ Works | |
| Graphics acceleration | ✅ Works | Metal 3, 1920x1080 |
| Wi-Fi | ✅ Works | Needs the [HeliPort](https://github.com/OpenIntelWireless/HeliPort) app. The macOS Wi-Fi menu will not work |
| Booting with FileVault on | ⚠️ Works so far | Tested only while the disk was still encrypting. See [FileVault](#filevault) |
| Battery level, switching between charger and battery | ✅ Works | Needs ECEnabler 1.0.6. With 1.0.5, Tahoe sees no battery and gives **no low battery warning** |
| Headphone jack | ❔ Not tested | The driver detects it |
| Sleep, Ethernet, DisplayPort, VGA, card reader | ❔ Not tested | |

If you test something on this list, please open an issue and say how it went.

## Before you boot

1. **Generate your own serials.** Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) with the model `MacBookPro16,4`, then fill in these fields under `PlatformInfo > Generic` in `EFI/OC/config.plist`:
   - `SystemSerialNumber`
   - `MLB`
   - `SystemUUID`
   - `ROM` (use your Ethernet MAC address without the colons)

   Never share a config that has your real values in it.
2. **Set up the BIOS.** These settings come from [Lost-Entrepreneur439's guide](https://github.com/Lost-Entrepreneur439/hp-elitebook-840-g3-hackintosh):
   - Secure Boot: off. Legacy Support: off
   - Fast Boot: off
   - SGX: off
   - VT-d: off. VT-x: on
   - Hyperthreading: on
   - Video memory: 64 MB or more
3. **Test from a USB stick first.** Copy the `EFI` folder to a FAT32 USB stick, restart, press **F9** and pick the stick. Only copy it to your internal drive once that works.
4. **Back up your current EFI** and keep a USB stick that you know boots.

New to this? Follow the [Dortania OpenCore guide](https://dortania.github.io/OpenCore-Install-Guide/) for making the macOS installer.

## Copying the EFI to your internal drive

Find the EFI partition on the disk that has macOS on it:

```sh
diskutil list
```

Disk numbers can change after a restart, so check every time. On this laptop the internal EFI was `disk0s1` on one boot and `disk1s1` on the next.

```sh
sudo diskutil mount diskXs1
```

Back up the existing `EFI` folder, then replace `EFI/BOOT` and `EFI/OC` with the ones from this repo.

## Upgrading from Sequoia

Update the EFI **before** you upgrade macOS. This laptop went into a boot loop after the upgrade because its EFI still had the kexts from Sequoia. It booted again with the versions listed below.

During setup, Tahoe also offers to turn on FileVault and shows you a recovery key. Save that key somewhere other than this laptop.

## Kexts

| Kext | Version | For |
|---|---|---|
| Lilu | 1.7.2 | Needed by several others |
| WhateverGreen | 1.7.1 | Graphics |
| VirtualSMC, SMCProcessor, SMCBatteryManager, SMCLightSensor | 1.3.8 | SMC and sensors |
| **IOAudioHDA** | **2.0.0** | **Sound on Tahoe** |
| AppleALC | 1.9.8 | Included but **disabled**. Only for Sequoia and older |
| **BlueToolFixup** | **2.7.2** | **Bluetooth on Tahoe** |
| IntelBluetoothFirmware, IntelBTPatcher | 2.4.0 | Intel Bluetooth |
| itlwm | 2.3.0 | Wi-Fi, used with HeliPort |
| IntelMausi | 1.0.8 | Ethernet |
| VoodooRMI | 1.4.2 | Trackpad |
| VoodooSMBus | 3.0 | Trackpad |
| VoodooPS2Controller | 2.3.7 | Keyboard |
| RestrictEvents | 1.1.6 | |
| **ECEnabler** | **1.0.6** | **Battery on Tahoe** |
| BrightnessKeys | 1.0.3 | Brightness keys |
| RTCMemoryFixup | 1.0.7 | |

**Using Sequoia or older?** Turn AppleALC on and IOAudioHDA off in `Kernel > Add`. Never run both. `alcid=3` is already set for AppleALC.

## Good to know

### Boot arguments

```
alcid=3 debug=0x100 keepsyms=1 agdpmod=vit9696 -v -no_compat_check amfi=0x80 ipc_control_port_options=0 revpatch=sbvmm
```

- `-v` shows text while booting. Remove it once everything is stable.
- `amfi=0x80` turns off some of macOS's code signing checks, which makes the system less secure. It came with the EFI this one is based on, and I haven't tested booting without it.

### FileVault

There is an [open OpenCore issue](https://github.com/acidanthera/bugtracker/issues/2499) where some people's passwords are rejected at startup on Tahoe. This laptop has booted normally with FileVault turned on, but only while the disk was still encrypting. Keep your recovery key somewhere safe either way.

### IOAudioHDA is new

It is a young project by a single developer. Keep a USB stick that boots without it. If it ever causes trouble, the boot argument `-iahdaoff` turns it off.

## Credits

This EFI is based on **[GeantW0rld/hp-elitebook-840-g3-hackintosh](https://github.com/GeantW0rld/hp-elitebook-840-g3-hackintosh)**, updated for Tahoe. Thank you!

- [Lost-Entrepreneur439](https://github.com/Lost-Entrepreneur439/hp-elitebook-840-g3-hackintosh): earlier 840 G3 EFI and the BIOS settings
- [chris1111](https://github.com/chris1111/IOAudioHDA): IOAudioHDA
- [Acidanthera](https://github.com/acidanthera): OpenCore, Lilu, WhateverGreen, VirtualSMC, AppleALC, BlueToolFixup, RestrictEvents, BrightnessKeys, VoodooPS2, RTCMemoryFixup, IntelMausi
- [OpenIntelWireless](https://github.com/OpenIntelWireless): itlwm, HeliPort, IntelBluetoothFirmware, IntelBTPatcher
- [Avery Black](https://github.com/averycblack/ECEnabler) and [VoodooSMBus](https://github.com/VoodooSMBus): ECEnabler, VoodooRMI, VoodooSMBus
- [Dortania](https://dortania.github.io/): the OpenCore guides

## Licenses

Every kext and tool here belongs to its own authors and keeps its own license. Follow the links above for the source code. IOAudioHDA is GPL-3.0, its source is at the [v2.0.0 release](https://github.com/chris1111/IOAudioHDA/releases/tag/v2.0.0), and its license files are in [licenses/IOAudioHDA](licenses/IOAudioHDA).

Use this at your own risk, and back up your data first. This project is not affiliated with Apple or HP.
