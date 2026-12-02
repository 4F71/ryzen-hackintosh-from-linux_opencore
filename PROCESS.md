# ryzen-hackintosh-from-linux_opencore: the process

From an empty HDD to a working Hackintosh.

This is the full story of the build: what I did, in what order, every wall I hit, and how each was solved. If you're attempting something similar on AMD hardware, the [checklist at the end](#checklist-for-next-time) might save you a few nights.

**Hardware:** Ryzen 5 1600 · RX 580 · Gigabyte B450M S2H · 320 GB HDD
**Constraints:** no access to a real Mac; everything prepared on Ubuntu; my existing Linux drive must not be touched.

---

## Part 1 — Preparation on Linux

### Gathering the pieces
I downloaded OpenCore 1.0.8, the five kexts (Lilu, VirtualSMC, WhateverGreen, AppleALC, RestrictEvents) and the AMD_Vanilla patches. Starting from OpenCore's `Sample.plist`, I built the `config.plist` with small Python scripts using `plistlib`. I tried ProperTree first, but editing the plist programmatically was more reliable and easier to repeat.

The main config changes at this stage:
- Added the kexts in the right load order (Lilu first)
- Appended all 25 AMD_Vanilla kernel patches
- Enabled `ProvideCurrentCpuInfo` (required by the AMD patches) and `DisableIoMapper`
- Generated an iMacPro1,1 SMBIOS with OpenCore's `macserial`
- Set `SecureBootModel` to `Disabled`, `ScanPolicy` to `0` and verbose boot (`-v`)
- Fixed a driver path: `Sample.plist` references `HfsPlus.efi`, but OpenCore 1.0.8 ships it as `OpenHfsPlus.efi`

### The first dead end: a full installer
My first plan was to download the full 12 GB macOS installer. Halfway through, I learned that Linux lacks the tools to turn that package into a bootable installer; only macOS can do it. I stopped the download.

The working approach is the **online recovery method**. OpenCore's `macrecovery.py` downloads Apple's small recovery image (`BaseSystem.dmg`, ~500 MB). Once booted, the recovery environment downloads the rest of macOS over the network.

### The first USB
I wiped an old USB stick and followed a common Linux recipe: a small FAT32 partition for OpenCore, plus an HFS+ partition with the recovery image written onto it by `dmg2img`. This layout is where the trouble started.

---

## Part 2 — The roadblocks

I physically removed my Linux drive before booting the target machine, so there was zero chance of erasing the wrong disk.

### 1. Stuck at `OS.dmg.root_hash`
**Symptom:** OpenCore's menu appeared, but booting the recovery stopped at:
```
[EB.LD.OFS|OPEN!] Err(0xE) <"usr\standalone\OS.dmg.root_hash">
[EB.BST.FBS|!] Err(0xE) <- EB.RH.LRH
```
**What I tried:**
- Rebuilt the USB the standard OpenCore way: put the `.dmg` and `.chunklist` in a `com.apple.recovery.boot` folder and let OpenCore load it directly. Same error.
- Switched from Ventura to Monterey recovery. Same error.
- Changed `csr-active-config` and other security settings. No effect.

**Cause:** Big Sur and newer recovery images verify a sealed system volume (SSV) during boot. The images I downloaded failed that check in this setup, and no config setting I tried would skip it.

**Fix:** Use a recovery from **before** Big Sur. **Catalina** uses the older `prelinkedkernel` boot path and never performs that check. You can upgrade later from inside macOS.

### 2. "No space left on device"
**Symptom:** The 500–700 MB recovery image wouldn't fit on the USB.
**Cause:** The OpenCore partition was only 200 MB, sized like an EFI partition.
**Fix:** Repartition the USB as **one large FAT32 partition**. OpenCore mounts the `.dmg` straight from that partition; no separate HFS+ partition or `dmg2img` is needed.

### 3. A silent freeze after `EXITBS:START`
**Symptom:** With Catalina, the bootloader stage completed, then the screen froze on its last line, `[EB|#LOG:EXITBS:START]`. Nothing for six minutes, fans still spinning. Switching display ports changed nothing.
**Cause:** AMD_Vanilla includes four `Force cpuid_cores_per_package` patches whose `Replace` value must contain **your CPU's physical core count**. I had left them at the default `00`, so the kernel believed the CPU had zero cores and hung before printing anything.
**Fix:** Set the second byte to `06` for a 6-core Ryzen 5 1600 (for example `b80000000000` → `b80600000000`). On the next boot the kernel printed `mcache: 12 CPU(s)` and kept going.

### 4. Black screen and reboot at the GUI
**Symptom:** The kernel log scrolled, the screen went black and the machine rebooted by itself. The crash was too fast to read.
**Diagnosis:** I added `debug=0x100`, which keeps a panic on screen instead of rebooting. The panic header scrolled off-screen behind a long kext list, but that list included **`AppleIntelCPUPowerManagement`**, an Intel-only driver known to panic on AMD.
**Fix:**
- `Kernel → Emulate → DummyPowerManagement = true`, which every AMD build needs
- `agdpmod=pikera`, a common RX 580 display fix (added at the same time, so I can't say which of the two was decisive)
- `PanicNoKextDump = true`, so any future panic header stays readable

The next boot reached the Apple logo, then the recovery screen.

### 5. A Russian-language recovery
**Cause:** `Sample.plist` ships with the recovery language (`prev-lang:kbd`) set to Russian.
**Fix:** I installed in Russian, switched macOS to my language afterwards, and changed the setting in the config. Harmless, but surprising.

### 6. No APFS option in Disk Utility
**Cause:** The target disk still had an old MBR partition table, and Disk Utility only showed the partition, not the disk.
**Fix:** View → **Show All Devices**, select the **whole disk**, scheme **GUID Partition Map**. I chose Mac OS Extended; the installer converted the disk to APFS on its own.

### 7. The installer loop (the hardest one)
**Symptom:** The installer ran for ~30 minutes, rebooted, and came straight back to the recovery screen to start over. This happened four times. Each time, OpenCore's menu showed only the USB recovery entry and auto-selected it when the countdown ran out.

**What I tried first:** I set the menu timeout to `0` so it would wait, and looked for the "macOS Installer" entry the second stage needed. It wasn't there; waiting didn't help.

**Cause:** By default, OpenCore only loads the APFS driver from **Big Sur or newer**. The first install stage had converted the disk to APFS with Catalina's older driver, and OpenCore refused to load it. The disk was invisible to the bootloader, so the second install stage could never be selected.

**Fix:** `UEFI → APFS → MinDate = -1` and `MinVersion = -1` (no version restriction). On the next boot the menu showed **macOS Installer**. The work from the previous run was still on disk, so the install simply continued: 14 minutes later the menu showed **Macintosh HD**, and the setup assistant appeared.

### 8. "Missing OS" without the USB
**Symptom:** After copying OpenCore onto the HDD and removing the USB, the firmware reported "Reboot and Select proper Boot device".
**Cause:** The firmware tried the disk's **legacy** boot entry. The same thing had happened once with the USB early on.
**Fix:** In the BIOS, set the **`UEFI OS (P0: …)`** entry as the first boot option and disable the legacy entry.

### 9. The countdown that kept choosing wrong
Throughout the install, OpenCore's 5-second countdown picked the default entry whenever I wasn't fast enough.
**Fix:** `Timeout = 0` during installation (the menu waits for you), then `3` once everything works, so macOS boots on its own.

---

## Part 3 — Making it permanent

1. **Clean-up:** removed verbose boot and debug flags, set the recovery language, disabled the Intel-only `SMCProcessor` kext and set the menu timeout to 3 seconds.
2. **OpenCore onto the HDD:** mounted the drive's EFI partition from macOS and copied the EFI folder there:
   ```bash
   sudo diskutil mount disk0s1
   cp -R /Volumes/OPENCORE/EFI /Volumes/EFI/
   ```
3. **BIOS:** `UEFI OS` entry first, legacy entry disabled, USB removed.

The machine now boots straight into macOS from its own drive.

A practical note: macOS commands were typed by hand on the new machine, so anything longer than a line was done on the Ubuntu side, where copy-paste works. Small things like that kept the night moving.

---

## Final configuration (the parts that mattered)

| Setting | Value | Why |
|---|---|---|
| AMD_Vanilla `cpuid_cores_per_package` | core count (`06`) | Kernel hangs silently otherwise |
| `Kernel → Emulate → DummyPowerManagement` | `true` | Intel power management panics on AMD |
| `Kernel → Quirks → ProvideCurrentCpuInfo` | `true` | Required by the AMD patches |
| `Kernel → Quirks → PanicNoKextDump` | `true` | Keeps panic messages readable |
| `UEFI → APFS → MinDate / MinVersion` | `-1` | Catalina's APFS driver is rejected otherwise |
| `UEFI → Drivers` | `OpenHfsPlus.efi` | Correct file name in OpenCore 1.0.8 |
| `Misc → Boot → Timeout` | `0` while installing, `3` after | Avoids auto-booting the wrong entry |
| `Misc → Security → SecureBootModel` | `Disabled` | |
| `boot-args` | `keepsyms=1 npci=0x2000 agdpmod=pikera` | Add `-v debug=0x100` while troubleshooting |
| `prev-lang:kbd` | your language | `Sample.plist` defaults to Russian |
| USB layout | GPT, one FAT32 partition, `EFI/` + `com.apple.recovery.boot/` | No `dmg2img`, no HFS+ partition |
| Recovery version | Catalina 10.15 | Newer images failed the SSV check |

---

## Checklist for next time

Almost every roadblock above is mentioned somewhere in the Dortania AMD guide. The lesson is to go through it **line by line before the first boot**, not after each failure:

- [ ] AMD_Vanilla core-count patches set to your physical core count
- [ ] `DummyPowerManagement` enabled
- [ ] `MinDate` / `MinVersion` set to `-1` if installing Catalina or older
- [ ] `Timeout = 0` for the duration of the install
- [ ] `debug=0x100` and `PanicNoKextDump` on while troubleshooting
- [ ] `prev-lang:kbd` changed from `Sample.plist`'s Russian default
- [ ] USB: one large FAT32 partition, recovery `.dmg` in `com.apple.recovery.boot`
- [ ] Boot the `UEFI:` entries, never the legacy ones
- [ ] Only the target drive connected during install

## What's next

- Audio (finding the right AppleALC layout-id)
- AMD CPU sensors with SMCAMDProcessor
- USB port mapping
- Re-enabling SIP
- Upgrading past Catalina once AMD_Vanilla compatibility is confirmed

---

*Credits for the tools and guides this build relied on are in the [README](README.md#credits).*
