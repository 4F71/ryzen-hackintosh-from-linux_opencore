# ryzen-hackintosh-from-linux_opencore

**macOS Catalina on a Ryzen 5 1600 + RX 580 Hackintosh, built entirely from Linux.**

I installed macOS Catalina on an AMD Ryzen desktop using OpenCore, without ever touching a real Mac. Every file was prepared on Ubuntu, from the OpenCore config to the bootable USB. Getting there took one long night, several reinstall attempts and nine distinct roadblocks. Each one had a concrete cause, and I've written all of them up.

**The full story, every error and how it was solved: [PROCESS.md](PROCESS.md)**

## Result

- macOS Catalina 10.15.7 boots from its own drive, no USB needed
- All 6 cores / 12 threads recognized, RX 580 driving the display
- Ethernet working out of the box
- The other operating systems' drives are left untouched (one OS per drive)

## Hardware

| Component | Model |
|---|---|
| CPU | AMD Ryzen 5 1600 (Zen 1, 6C/12T) |
| GPU | AMD Radeon RX 580 |
| Motherboard | Gigabyte B450M S2H |
| macOS drive | 320 GB Samsung HDD |
| Prep machine | Ubuntu laptop |

## Software

| | Version |
|---|---|
| Bootloader | OpenCore 1.0.8 |
| Kexts | Lilu 1.7.2, VirtualSMC 1.3.8 (+SMCSuperIO), WhateverGreen 1.7.1, AppleALC 1.9.8, RestrictEvents 1.1.6 |
| AMD kernel patches | AMD_Vanilla |
| SMBIOS | iMacPro1,1 |
| macOS | Catalina 10.15.7 |

## Highlights

- **No Mac required.** Linux can't build a full macOS installer, so I used OpenCore's `macrecovery.py` to pull Apple's recovery image and let the installer download the rest over the network.
- **The newest recovery isn't always the right one.** Ventura and Monterey recovery images hit a signed-system-volume check I couldn't get past. Catalina's older boot path avoided it entirely.
- **AMD needs its own care.** A core-count patch left at its default froze the kernel silently, and an Intel-only power-management driver crashed the GUI. Both are one-line fixes once you know where to look.
- **The installer loop.** For four install attempts, every reboot went straight back to the start. The cause turned out to be OpenCore refusing Catalina's older APFS driver, which made the target disk invisible.

## Credits

This build stands entirely on the work of the Hackintosh community:

- **[Acidanthera](https://github.com/acidanthera):** [OpenCore](https://github.com/acidanthera/OpenCorePkg), [Lilu](https://github.com/acidanthera/Lilu), [VirtualSMC](https://github.com/acidanthera/VirtualSMC), [WhateverGreen](https://github.com/acidanthera/WhateverGreen), [AppleALC](https://github.com/acidanthera/AppleALC), [RestrictEvents](https://github.com/acidanthera/RestrictEvents), and the `macrecovery.py` and `macserial` utilities bundled with OpenCore
- **[AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla):** AMD_Vanilla kernel patches that make Ryzen CPUs bootable on macOS
- **[Dortania](https://dortania.github.io/OpenCore-Install-Guide/):** the OpenCore Install Guide, which most of the fixes trace back to
- **[CorpNewt](https://github.com/corpnewt):** [ProperTree](https://github.com/corpnewt/ProperTree) and [gibMacOS](https://github.com/corpnewt/gibMacOS)
- **The community forums** (InsanelyMac, AMD-OSX forum, GitHub issues) whose threads described the same errors I ran into
- Troubleshooting was done together with **Claude** (Anthropic) as an AI assistant

macOS is Apple's software. This repo contains no Apple files, no EFI folder and no serial numbers. It's a write-up only.

## Disclaimer

Done for learning and personal use. Running macOS on non-Apple hardware is against Apple's macOS licence.
