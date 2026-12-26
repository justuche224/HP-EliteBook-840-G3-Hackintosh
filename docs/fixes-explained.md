# Sound, Bluetooth and battery on Tahoe, explained

What broke on the HP EliteBook 840 G3, why, and how each fix was checked. Tested on macOS 26.7.5 (25G450) with OpenCore 1.0.8 in December 2026.

If you already have your own EFI, you can apply just these changes instead of using the whole folder.

## Sound

### What it looked like

- System Settings showed no speakers and no microphone.
- `system_profiler SPAudioDataType` listed no devices at all.
- AppleALC was loaded, but did nothing.

### Why

Apple removed `AppleHDA.kext` from Tahoe. AppleALC doesn't play sound itself. It patches AppleHDA to support your audio chip, so without AppleHDA it has nothing to patch. Trying other `alcid` values won't help.

### The fix

IOAudioHDA drives the audio chip directly, so it needs neither AppleHDA nor AppleALC.

1. Download [IOAudioHDA 2.0.0](https://github.com/chris1111/IOAudioHDA/releases/tag/v2.0.0) and put `IOAudioHDA.kext` in `EFI/OC/Kexts`.
2. In `config.plist`, under `Kernel > Add`, set **AppleALC** to `Enabled = false`. The two must not run together.
3. Add a new entry under `Kernel > Add`:

   | Key | Value |
   |---|---|
   | Arch | `x86_64` |
   | BundlePath | `IOAudioHDA.kext` |
   | Enabled | `true` |
   | ExecutablePath | `Contents/MacOS/IOAudioHDA` |
   | PlistPath | `Contents/Info.plist` |
   | MinKernel, MaxKernel | empty |

4. Check the config with the `ocvalidate` that matches your OpenCore version.
5. Turn the volume down, shut down, and start up again.

No layout ID, root patch or SIP change is needed.

### How to check it

```sh
ioreg -l -w0 | grep IOAudioHDA
```

On this laptop it reports:

| Key | Value |
|---|---|
| `IOAudioHDAState` | `engine-active-in-out` |
| `IOAudioHDAController` | `8086:9d70` |
| Codec | `0x14f150f4` (Conexant CX20724) |
| `IOAudioHDASpeakerPath` | `DAC 0x10 -> Pin 0x17` |
| `IOAudioHDAHeadphonePath` | `DAC 0x11 -> Pin 0x1d` |
| `IOAudioHDAMicPath` | `Pin 0x1a -> ADC 0x13` |

### Other options we looked at

- **Putting AppleHDA back with a root patch.** Many videos show this. It changes macOS system files, needs SIP partly turned off, and has to be redone after macOS updates.
- **[SimpleHDA](https://github.com/laobamac/SimpleHDA).** Also loads from the EFI. Not tested here.
- **A USB sound card or Bluetooth.** Neither one depends on AppleHDA.

## Bluetooth

### What it looked like

- Bluetooth would not turn on.
- `system_profiler SPBluetoothDataType` showed `Address: NULL`, `State: Off` and `Chipset: BCM_4350C2`.
- All three Bluetooth kexts were loaded, and the Intel Bluetooth device was visible over USB.

An address of `NULL` means the controller never started. That is different from Bluetooth just being switched off.

### Why

Two separate things were missing:

1. **Two NVRAM keys.** The [BlueToolFixup documentation](https://github.com/acidanthera/BrcmPatchRAM#bluetoolfixupkext) says they must be set for Intel Bluetooth to work.
2. **Tahoe support.** BlueToolFixup 2.6.9 is too old for macOS 26. Version 2.7.2 adds the Bluetooth patches for it.

On Sequoia, adding the keys was enough and 2.6.9 worked. On Tahoe, with the keys in place but still on 2.6.9, the `NULL` address came back. Bluetooth started working again after updating to 2.7.2.

### The fix

1. Replace `BlueToolFixup.kext` with the one from [BrcmPatchRAM 2.7.2](https://github.com/acidanthera/BrcmPatchRAM/releases/tag/2.7.2) or newer. You don't need the other kexts in that download for an Intel card.
2. Keep `IntelBluetoothFirmware.kext` and `IntelBTPatcher.kext` (2.4.0 here). Don't use `IntelBluetoothInjector.kext` on Monterey or newer.
3. In `config.plist`, add these under `NVRAM > Add > 7C436110-AB2A-4BBB-A880-FE41995C9F82`:

   | Key | Type | Value |
   |---|---|---|
   | `bluetoothExternalDongleFailed` | Data | `00` |
   | `bluetoothInternalControllerInfo` | Data | `0000000000000000000000000000` |

4. Add both key names under `NVRAM > Delete` with the same ID, so OpenCore resets them on every boot.
5. Shut down completely, wait about 10 seconds, and start up again. Don't just restart.

### How to check it

`system_profiler SPBluetoothDataType` should now show `State: On`. On this laptop the chipset reads `THIRD_PARTY_DONGLE`, which is fine.

## Battery

### What it looked like

- No battery icon or percentage, although it worked on Sequoia.
- `pmset -g batt` showed only `Now drawing from 'AC Power'`, with no battery listed.
- `ioreg -r -c AppleSmartBattery` showed `"BatteryInstalled" = No`.
- The startup log had 116 `AE_BAD_PARAMETER` errors from the embedded controller, the chip that holds the battery data.

macOS doesn't warn you about a low battery in this state, so the laptop can switch off without notice.

### Why

HP stores battery data in embedded controller fields that are longer than macOS can read by itself. ECEnabler fixes that. Version 1.0.5 only supports macOS up to Sequoia, so on Tahoe it still loads but does nothing.

### The fix

Replace `ECEnabler.kext` with [version 1.0.6](https://github.com/averycblack/ECEnabler/releases/tag/1.0.6), which adds Tahoe support. No config changes are needed. Shut down completely and start up again.

### How to check it

```sh
pmset -g batt
```

It should list `InternalBattery-0` with a percentage. On this laptop the startup errors dropped from 116 to 2.

## A pattern worth knowing

The Bluetooth and battery problems had the same cause. Many kexts that depend on Lilu have a built-in limit on the newest macOS they support. Past that limit they **still show up as loaded**, but do nothing. If something stops working after a macOS upgrade, check that kext's release notes for support for your macOS version, even if it looks like it's running.

## The boot loop after upgrading

After upgrading from Sequoia 15.8.5, macOS started loading and then restarted over and over. OpenCore was already on 1.0.8, but the EFI still had the older kexts. The laptop booted with these updates:

| Kext | Boot loop | Working |
|---|---|---|
| Lilu | 1.7.0 | 1.7.2 |
| WhateverGreen | 1.6.9 | 1.7.1 |
| VirtualSMC and its plugins | 1.3.5 | 1.3.8 |
| AppleALC | 1.9.4 | 1.9.8 |
| RestrictEvents | 1.1.5 | 1.1.6 |

They were all updated together, so we don't know which one mattered most.

**Watch out for OCAuxiliaryTools.** Its built-in kext list can be older than what you have. Here it offered Lilu 1.6.2 when 1.7.0 was installed. Check the version numbers before you tick anything in its sync window.

**Check that your kexts copied fully.** At one point a copy of this EFI on the USB stick had lost every kext program file, and could not work. This should print `27` for the EFI in this repo:

```sh
find EFI/OC/Kexts -type f -path '*Contents/MacOS/*' ! -name '._*' | wc -l
```
