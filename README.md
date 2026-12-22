# BTLEAdvFixup (modified for one HP laptop)

**This is not the official project.** It is a modified copy of BTLEAdvFixup, a Lilu plugin, changed and tested for a
single hackintosh (HP ProBook 4 G1i, Intel AX211 Bluetooth `8087:0033`, macOS Tahoe 26.7.3 25G342). Report problems
with the original plugin upstream only if you can reproduce them with the upstream build.
The source was modified in December 2026; the commit history shows each change.

## Credits and license

- **BTLEAdvFixup** is part of [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm),
  GPL-3.0-only. This repository starts from its commit `d11dfc9` (ForbiddenItlwm 0.7.0-beta.4, BTLEAdvFixup 0.9.13).
- **Hands-free audio and software IRK resolution** (`-btleadvhfpcodec`, `-btleadvswirk`) were ported from
  [mor3a/ForbiddenItlwmEnhanced](https://github.com/mor3a/ForbiddenItlwmEnhanced) commit `88c6b8c` (GPL).
- **IntelBTPatcher** ([OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)):
  the HCI hook follows it.
- **BlueToolFixup** ([acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM)): the page hook follows it.

GPL-3.0-only, full text in [LICENSE](LICENSE). The software comes with no warranty.

## What it is

The plugin lets macOS start Bluetooth LE advertising (needed by AirDrop) on an Intel controller, by patching
`bluetoothd` pages in memory and adjusting HCI commands. The upstream description of every base feature and flag is in
[BTLEAdvFixup/README.md](BTLEAdvFixup/README.md). That file is upstream's text: it does not cover the changes below.

## Versions in this repository

One commit per version. No binaries are published.

| Version | Change |
|---|---|
| 0.9.13 | Unmodified upstream source. |
| 0.9.13e1 | Ports `-btleadvhfpcodec` and `-btleadvswirk` from the fork, with fixes (root-only sysctl, CVSD headsets left stock, LE scan restored after a remote hang-up). This build never loaded on the test machine (non-KPI symbol, invalid version string). |
| 0.9.14d1 | Valid version string. |
| 0.9.14d2 | mSBC cannot work on this controller through macOS's mSBC path, so that gate is left stock (mSBC-only headsets use CVSD). Command Completes of the kext's own commands become No-Operation completes. The SCO re-framer checks the handle. |
| 0.9.14d3 | Keeps re-framing until Disconnection Complete, not until the Disconnect command. |
| 0.9.14d4 | Read-only ioreg counters. |
| 0.9.14d5 | Header-driven re-framer for incoming SCO (the headset microphone), whole packets only. |
| 0.9.14d6 | Optional re-pack of outgoing SCO into 60-byte packets (`debug.btleadv_sco_outpack`, default 0). **This is the version installed on the test machine.** |

There is no 0.9.14d7. A later investigation of `bluetoothd` crashes (EXC_GUARD when controller initialization fails
after a panic or unclean shutdown) concluded that the stock daemon faults on purpose and that this plugin is not the
cause, so nothing was built.

## Boot flags

Upstream flags (details in [BTLEAdvFixup/README.md](BTLEAdvFixup/README.md)): `-btleadv` (required), `-btleadvoff`,
`-btleadvnoapfs`, `-btleadvlog`, `-btleadvnodupfilter`, `-btleadvlocalkeys`, `-btleadvirklist`.

Added here, both opt-in. Without them the 0.9.14 builds are meant to behave like 0.9.13.

- `-btleadvhfpcodec`: wide-band hands-free audio for AirPods (UWBS, AAC-ELD 24 kHz) over the Intel controller.
  - `debug.btleadv_hfp_lock` (root): 1 refuses SCO setup, so an app cannot switch the headset to hands-free mode.
  - `debug.btleadv_sco_outpack` (root): 1 re-packs outgoing SCO packets. Default 0.
- `-btleadvswirk`: resolves paired devices' private addresses in software instead of in the controller. Implies
  `-btleadvirklist`; use it in its place.

Check that your boot-args stay below the kernel's 1023-character limit.

## Which macOS builds it matches

- The base features follow upstream's per-version patterns (Tahoe, Sequoia, Sonoma, Ventura), listed in
  [BTLEAdvFixup/README.md](BTLEAdvFixup/README.md).
- The added `bluetoothd` patterns for `-btleadvhfpcodec` were checked **only on Tahoe 26.7.3 (25G342), x86_64**.
  `tools/scan_hfp_sigs.py /usr/sbin/bluetoothd` reports whether they occur in a binary.

## Unverified

- Whether `debug.btleadv_sco_outpack=1` fixes silent audio from the call to AirPods.
- The 0.9.14d5 fix for the microphone direction has no recorded hardware verification.
- `-btleadvswirk` has not been used on hardware here (the controller's own resolving list works on the AX211). If the
  other device rotates its private address after it was added to the accept list, that entry is stale until `bluetoothd`
  adds it again.
- Only the Tahoe target of this modified tree was built. Sequoia, Sonoma and Ventura builds are untested.
- Choppy AirPods call audio seen on battery was traced to host CPU load, not to this plugin, and is not fixed by it.

## Build

Needs the Xcode Command Line Tools. Third-party code is not included. Put these in one folder (here `deps/`):

- `MacKernelSDK` from [acidanthera/MacKernelSDK](https://github.com/acidanthera/MacKernelSDK) (upstream tested commit
  `3f75008`). It needs `Library/x86_64/libkmod.a`; if your copy lacks it, copy the one from the Command Line Tools SDK.
- A **DEBUG** `Lilu.kext` from [acidanthera/Lilu](https://github.com/acidanthera/Lilu/releases); its
  `Contents/Resources` holds the SDK headers.

```sh
python3 tools/build_btleadv.py --out build --tree deps            # Tahoe (default)
python3 tools/build_btleadv.py --out build --tree deps --target sequoia   # or sonoma, ventura
```

The same source and dependencies give the same bytes on the same day; Lilu's headers embed the build date.

## Tests

Host tests, no controller needed:

```sh
for t in tests/*.cpp; do c++ -std=c++17 -I BTLEAdvFixup "$t" -o /tmp/btleadv_test && /tmp/btleadv_test || echo "FAIL $t"; done
for t in tests/*.py; do python3 "$t"; done
```

The pattern tests read `/usr/sbin/bluetoothd` and expect the Tahoe build. On a machine where the plugin is running,
that file reads back with patches applied, so a pattern can be reported as missing.

## Install notes

- Load Lilu first. Remove IntelBTPatcher (both hook the same functions). BlueToolFixup and IntelBluetoothFirmware are
  still needed; see upstream's [INSTALL.md](https://github.com/retropineaple/ForbiddenItlwm/blob/d11dfc9/docs/INSTALL.md).
- Keep a copy of your working EFI. Before a macOS update, remove `-btleadv` and the other `-btleadv*` flags.
