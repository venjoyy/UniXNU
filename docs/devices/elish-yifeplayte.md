# Xiaomi Pad 5 Pro Wi-Fi \(M2105K81AC\) \(YifePlayte\)

[YifePlayte/UniXNU-elish](https://github.com/YifePlayte/UniXNU-elish)

<div v-pre>

Xiaomi Pad 5 Pro Wi-Fi \(elish, SM8250-AC, 6 GiB/128 GiB target\). UEFI/UniXNU menu, DarwinBoot EBS, XNU entry/pre-MMU and IOKitBSDInit root-mount panic observed on device via RAM-only fastboot boot; storage/userspace bring-up pending.

Source record: [porting.toml](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/porting.toml), `0f4a02f5d1be2ef42405d8169bd0d8406f08c69a`.

This page is generated from the device record.

| Area | Status |
| --- | --- |
| [Configuration](#configuration) | `implemented` |
| [Firmware and boot](#firmware) | `device-verified` |
| [CPU and interrupts](#cpu) | `planned` |
| [Memory and DMA](#memory) | `planned` |
| [Storage and root](#storage) | `planned` |
| [Display](#display) | `planned` |
| [Input](#input) | `planned` |
| [GPU](#gpu) | `planned` |
| [Network](#network) | `planned` |
| [Audio](#audio) | `planned` |
| [Power](#power) | `planned` |
| [Image assembly](#packaging) | `device-verified` |
| [Diagnostics](#diagnostics) | `implemented` |
| [cellular](#cellular) | `not-applicable` |

## Configuration {#configuration}

`implemented`

Components: `ArmDTPlatform`, `ArmCpu`, `SoftwareAES`, `XnuPrelink`, `DarwinBoot`.

### Hardware and dependencies {#configuration-inputs}

- elish Wi-Fi target M2105K81AC, SM8250-AC, iPadOS 17.7.11 21H461 \(iPad7,1 / J120AP\).

### Configuration {#configuration-configuration}

- board.toml, feeds.toml, configs/elish\_defconfig, dts/elish.dts and patches/xnu/series resolve against UniXNU e7bddb9 + SM8250 common 166235ec.

### Procedure {#configuration-procedure}

- Ran unixnu defconfig, status --json, tree and release --check --no-deps; 64 patches resolved.

### Development findings {#configuration-findings}

- The build-relevant source files were imported from crystalWinter666/UniXNU-elish@244061c with provenance; this repository has a new history.
- The connected target \(serial 9d42c558\) is a 6 GiB/128 GiB elish on V816.0.2.0.TKYCNXM; live FDT/GPT replaced the 8 GiB/256 GiB reference values in dts/elish.dts and board.toml. Real fastboot reports unlocked; Android props are spoofed.
- package.yml now applies unixnu-build-support.patch, unixnu-fat-initrd.patch and darwinboot-fat-initrd.patch before building firmware.

### Completion criteria {#configuration-completion}

- All source pins resolve; every selected component has a record; status shows the intended overrides and patch order.

### Current limits {#configuration-limits}

- Target memory/userdata values are measured \(6 GiB/128 GiB\); verified-root userdata install remains unauthorized; UEFI menu has no physical button input driver yet.

### Next action {#configuration-next_action}

- Keep the target-unit values; add UEFI button input only if menu interaction is needed.

### Evidence {#configuration-evidence}

- `host`: [defconfig/status/tree passed; release --check resolved 64 patches; porting-record and static preflight passed.](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>./unixnu release --check --no-deps --os ipados-17.7.11-21H461 -D /home/yifeplayte/git/UniXNU-elish</code>. Revision: `c438bf835fdcc14b28ef55a9ea6f1d4843aa068e`.

## Firmware and boot {#firmware}

`device-verified`

Components: `DarwinBoot`.

### Hardware and dependencies {#firmware-inputs}

- elishPkg from crystalWinter666/uefi-elish@1ea56040 over uefi-sheng 66421cb7; public Device-Binaries pipa EnvDxe/SmemDxe; Gic-Spurious patch.

### Configuration {#firmware-configuration}

- board.toml \[firmware\] selects elish.dsc and 3 MiB DEBUG\_CLANGPDB FD; core UniXNURamDiskDxe and DarwinBoot apply the FAT suffix/child patches.

### Procedure {#firmware-procedure}

- Applied patches/unixnu-fat-initrd.patch to core and patches/darwinboot-fat-initrd.patch to drivers/DarwinBoot, then built firmware on Linux with clang 23.
- Booted firmware-only probe and stage-1 boot.img RAM-only via Windows fastboot 37.0.0 from WSL.

### Development findings {#firmware-findings}

- Final FD: SILICIUM\_UEFI.fd, 3,145,728 bytes, SHA-256 e5750944a90d3923143bb533226e96201e68be4433f02d1aa99953e97b4291aa \(supersedes pre-FAT-patch 00462de9...\).
- Device photos show Project Silicium/UEFI log, UniXNU menu \(4 entries, default xnu, timeout 3000 ms\), DarwinBoot green EBS band, blue XNU-entry and magenta pre-MMU bands, then XNU IOKitBSDInit root-mount panic.
- UEFI menu volume keys are unresponsive because no physical button input driver is included in the firmware.

### Completion criteria {#firmware-completion}

- Firmware image builds; device entry, framebuffer and memory handoff require real-device verification.

### Current limits {#firmware-limits}

- Device entry/framebuffer/EBS verified; no UEFI physical button input driver; storage/userspace not yet verified.

### Next action {#firmware-next_action}

- Add a UEFI button input driver only if interactive menu selection is needed; proceed to root medium testing when authorized.

### Evidence {#firmware-evidence}

- `host`: [SILICIUM\_UEFI.fd rebuilt with FAT initrd patches: 3,145,728 bytes, SHA-256 e5750944a90d3923143bb533226e96201e68be4433f02d1aa99953e97b4291aa.](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>./unixnu build firmware -D /home/yifeplayte/git/UniXNU-elish --uefi /home/yifeplayte/git/uefi-elish --edk2 /home/yifeplayte/git/uefi-elish/Mu_Basecore -j 8</code>. Revision: `709beb804b26fa5bdbbd5324807382613d01e3cb`.
- `device`: [Firmware probe and stage-1 boot.img fastboot boot OKAY; photos show Project Silicium log, UniXNU menu and DarwinBoot green EBS band before XNU entry.](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>fastboot boot elish-uefi-probe.img; fastboot boot boot.img</code>. Revision: `709beb804b26fa5bdbbd5324807382613d01e3cb`.

## CPU and interrupts {#cpu}

`planned`

### Hardware and dependencies {#cpu-inputs}

- Identify the cpu and interrupts hardware, resources and existing component interfaces for this board.

### Configuration {#cpu-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for cpu and interrupts.

### Procedure {#cpu-procedure}

- Follow the cpu and interrupts stage in the porting guide and record the actual commands.

### Development findings {#cpu-findings}

- Collect the first cpu and interrupts observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#cpu-completion}

- Every enabled CPU reaches its entry checkpoint and timer/IPI handling works on each enabled CPU.

### Current limits {#cpu-limits}

- No per-core XNU bring-up verified in this repository.

### Next action {#cpu-next_action}

- Verify CPU entry and timer/IPI on device.

### Evidence {#cpu-evidence}

Collect evidence using the next action.

## Memory and DMA {#memory}

`planned`

### Hardware and dependencies {#memory-inputs}

- Identify the memory and dma hardware, resources and existing component interfaces for this board.

### Configuration {#memory-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for memory and dma.

### Procedure {#memory-procedure}

- Follow the memory and dma stage in the porting guide and record the actual commands.

### Development findings {#memory-findings}

- Live FDT on target serial 9d42c558: 943,072 bytes, SHA-256 20be477e5f9b65335c34ad3888199bb600af366f72870c3eedaf8167ad0de889; 6 GiB banks 0x80000000+0x3cc00000 and 0xc0000000+0x140000000 \(span 0x180000000\).
- GPT on 128 GiB /dev/block/sda: 125,501,964,288 bytes, 4 KiB LBAs, userdata LBA 2686976..30640122; primary/backup CRCs pass and entries match.
- dts/elish.dts and board.toml were updated; DarwinBoot green EBS band and XNU execution through IOKitBSDInit observed on device.

### Completion criteria {#memory-completion}

- All handoff regions are accounted for and each enabled DMA engine accesses its allocated range with the documented cache policy.

### Current limits {#memory-limits}

- Banks and userdata geometry measured; full UEFI/XNU memory ownership and DMA paths remain unverified.

### Next action {#memory-next_action}

- Capture/compare the accepted ExitBootServices map if further memory work is needed.

### Evidence {#memory-evidence}

- `device`: [Root ADB read live FDT \(943,072 bytes, SHA-256 20be477e...\) and both GPT copies \(CRC valid, identical entries\); target is 6 GiB/128 GiB.](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>adb exec-out su -c 'cat /sys/firmware/fdt'; adb exec-out su -c 'dd if=/dev/block/sda ...'</code>. Revision: `709beb804b26fa5bdbbd5324807382613d01e3cb`.

## Storage and root {#storage}

`planned`

Components: `RamBlock`, `AppleKeyStoreState`.

### Hardware and dependencies {#storage-inputs}

- Identify the storage and root hardware, resources and existing component interfaces for this board.

### Configuration {#storage-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for storage and root.

### Procedure {#storage-procedure}

- Follow the storage and root stage in the porting guide and record the actual commands.

### Development findings {#storage-findings}

- Collect the first storage and root observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#storage-completion}

- Host: register, clock, link and SMMU facts match the board inventory.
- Reads: SCSI capacity, GPT and known blocks are correct; OS/SystemOS windows stay within userdata.
- Root: the configured volume mounts and launchd starts. Persistence: writes survive reboot within the allocated Data region.

### Current limits {#storage-limits}

- UFS root/Data not verified in this repository; no partition write authorized.

### Next action {#storage-next_action}

- Verify read-only UFS root and RAM Data on device before enabling persistence.

### Evidence {#storage-evidence}

Collect evidence using the next action.

## Display {#display}

`planned`

Components: `GopFramebuffer`.

### Hardware and dependencies {#display-inputs}

- Identify the display hardware, resources and existing component interfaces for this board.

### Configuration {#display-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for display.

### Procedure {#display-procedure}

- Follow the display stage in the porting guide and record the actual commands.

### Development findings {#display-findings}

- Collect the first display observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#display-completion}

- A known frame appears with correct geometry and colors, then userland presentation and backlight controls work.

### Current limits {#display-limits}

- Host firmware-only image built; no device display evidence in this repository.

### Next action {#display-next_action}

- Verify UniXNU menu and XNU panic screen on device.

### Evidence {#display-evidence}

Collect evidence using the next action.

## Input {#input}

`planned`

Components: `QcomGeniSpi`.

### Hardware and dependencies {#input-inputs}

- Identify the input hardware, resources and existing component interfaces for this board.

### Configuration {#input-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for input.

### Procedure {#input-procedure}

- Follow the input stage in the porting guide and record the actual commands.

### Development findings {#input-findings}

- Collect the first input observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#input-completion}

- Touches map to the display, simultaneous contacts keep stable IDs, release events arrive, and buttons produce expected HID reports.

### Current limits {#input-limits}

- Touch code is imported for later bring-up; no device evidence in this repository.

### Next action {#input-next_action}

- Verify physical touch on device.

### Evidence {#input-evidence}

Collect evidence using the next action.

## GPU {#gpu}

`planned`

### Hardware and dependencies {#gpu-inputs}

- Identify the gpu hardware, resources and existing component interfaces for this board.

### Configuration {#gpu-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for gpu.

### Procedure {#gpu-procedure}

- Follow the gpu stage in the porting guide and record the actual commands.

### Development findings {#gpu-findings}

- Collect the first gpu observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#gpu-completion}

- GPU submissions complete, mapping/fence handling is correct, a known image renders, and the selected Metal client presents it.

### Current limits {#gpu-limits}

- No GPU implementation selected for the initial attempt.

### Next action {#gpu-next_action}

- Defer to P4 after basic bring-up.

### Evidence {#gpu-evidence}

Collect evidence using the next action.

## Network {#network}

`planned`

### Hardware and dependencies {#network-inputs}

- Identify the network hardware, resources and existing component interfaces for this board.

### Configuration {#network-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for network.

### Procedure {#network-procedure}

- Follow the network stage in the porting guide and record the actual commands.

### Development findings {#network-findings}

- Collect the first network observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#network-completion}

- Scanning, association, address configuration and sustained receive/transmit traffic pass with the selected firmware.

### Current limits {#network-limits}

- No wireless driver selected for the initial attempt.

### Next action {#network-next_action}

- Defer to P3.

### Evidence {#network-evidence}

Collect evidence using the next action.

## Audio {#audio}

`planned`

### Hardware and dependencies {#audio-inputs}

- Identify the audio hardware, resources and existing component interfaces for this board.

### Configuration {#audio-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for audio.

### Procedure {#audio-procedure}

- Follow the audio stage in the porting guide and record the actual commands.

### Development findings {#audio-findings}

- Collect the first audio observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#audio-completion}

- Each declared route carries the selected audio format through playback or capture and handles start/stop correctly.

### Current limits {#audio-limits}

- No audio implementation selected for the initial attempt.

### Next action {#audio-next_action}

- Defer to P3.

### Evidence {#audio-evidence}

Collect evidence using the next action.

## Power {#power}

`planned`

### Hardware and dependencies {#power-inputs}

- Identify the power hardware, resources and existing component interfaces for this board.

### Configuration {#power-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for power.

### Procedure {#power-procedure}

- Follow the power stage in the porting guide and record the actual commands.

### Development findings {#power-findings}

- Collect the first power observation, its cause when established, and the resulting implementation decision.

### Completion criteria {#power-completion}

- Declared power controls and battery readings match observations; each claimed sleep/resume transition restores its dependent peripherals.

### Current limits {#power-limits}

- No power/battery implementation selected for the initial attempt.

### Next action {#power-next_action}

- Defer to P2.

### Evidence {#power-evidence}

Collect evidence using the next action.

## Image assembly {#packaging}

`device-verified`

Components: `XnuPrelink`, `DarwinBoot`.

### Hardware and dependencies {#packaging-inputs}

- iPadOS 17.7.11 21H461 IPSW kernelcache and trust caches; local platform seed \(not committed\); target 6 GiB/128 GiB live FDT/GPT; host Linux toolchain built with scripts/linux/setup-toolchain.py.

### Configuration {#packaging-configuration}

- board.toml \[payload\]/\[payload.adt\] uses target dram\_size 0x180000000 and userdata LBAs 2686976..30640122; bootimg uses the 3 MiB SILICIUM\_UEFI.fd \(FD SHA-256 e5750944...\) and dts/elish.dts; ABL initrd FAT suffix patches applied to core/DarwinBoot.

### Procedure {#packaging-procedure}

- Applied unixnu-fat-initrd.patch to UniXNU and darwinboot-fat-initrd.patch to drivers/DarwinBoot, rebuilt firmware and boot images.
- Built stage-1 payload/boot.img for the target 6 GiB/128 GiB unit with trust cache and local platform seed.
- Booted firmware-only probe, an initial pre-patch stage-1 image, and the final stage-1 boot.img RAM-only via Windows fastboot 37.0.0.
- Built the offline verified-root variant \(root-build/\) from userdata-root.img and root-digests.bin; not booted on device.

### Development findings {#packaging-findings}

- Firmware-only probe: elish-uefi-probe.img, 651,264 bytes, SHA-256 53beb97aace59da6f7096aba6d2782d0c96a8e786c9324fdf63cda46566db3dd; device showed UniXNU menu and timed out/powered off \(no payload entries\).
- XNU kernel.macho: 51,204,096 bytes, SHA-256 07e014ad455dd5783e705fa67ff0883e18791414bfb9de50c2df10966447a1fe; kernel.json loadable=false and runtime\_qualified=false.
- Final stage-1 payload.img: 67,108,864 bytes, SHA-256 5f0c23dcbe175792de6bb18cc0d915dde8f6aa04c43f4d9673036d50f08f7ba8; payload kernel ff684e5b...; ADT 6162f23b...; trust cache 7416ca...; fsck.fat clean.
- Final stage-1 boot.img: 67,760,128 bytes, SHA-256 70d951a8fa507cb7406e3d3040c120773b4160050b59694179e722153d2e8270; FD e5750944...; device photos confirm UniXNU menu -&gt; green EBS -&gt; blue XNU entry -&gt; magenta pre-MMU -&gt; IOKitBSDInit root-mount panic.
- Verified-root root-build: kernel 0b9df292...; payload 48f5b8b7...; boot 076c5486...; root-digests d33ea5be...; no Data seed; not device-tested.

### Completion criteria {#packaging-completion}

- Kernel and prelink succeed, payload contains all declared inputs, and the boot image matches the bootloader format and size limit.

### Current limits {#packaging-limits}

- Stage-1 device execution verified through IOKitBSDInit root-mount panic; kernels are experimental \(loadable=false\); verified-root/Data paths require userdata install authorization; no partition write performed.

### Next action {#packaging-next_action}

- Obtain explicit authorization for a userdata root-policy test or prepare Data seed; otherwise continue read-only diagnostics.

### Evidence {#packaging-evidence}

- `host`: [Firmware-only Android v3 probe built: 651,264 bytes, SHA-256 53beb97aace59da6f7096aba6d2782d0c96a8e786c9324fdf63cda46566db3dd.](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>./unixnu bootimg -D /home/yifeplayte/git/UniXNU-elish --uefi /home/yifeplayte/git/uefi-elish --fd .../SILICIUM_UEFI.fd --dtb .../hardware.dtb --output .../elish-uefi-probe.img</code>. Revision: `c438bf835fdcc14b28ef55a9ea6f1d4843aa068e`.
- `host`: [Stage-1 kernel 07e014ad...; payload 5f0c23dc... \(6 GiB/128 GiB ADT 6162f23b...\); boot.img 70d951a8...; root-build payload 48f5b8b7...; boot 076c5486....](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>./unixnu build payload ...; ./unixnu bootimg ...</code>. Revision: `709beb804b26fa5bdbbd5324807382613d01e3cb`.
- `device`: [Windows fastboot accepted stage-1 boot.img \(Sending OKAY 1.808 s, Booting OKAY 0.304 s\). Photos show UEFI log, UniXNU menu 4 entries default xnu timeout 3000 ms, green/blue/magenta bands, then IOKitBSDInit.cpp:985 Failed to mount root device panic. RAM-only; no partition write.](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>fastboot boot boot.img</code>. Revision: `709beb804b26fa5bdbbd5324807382613d01e3cb`.

## Diagnostics {#diagnostics}

`implemented`

### Hardware and dependencies {#diagnostics-inputs}

- Identify the diagnostics hardware, resources and existing component interfaces for this board.

### Configuration {#diagnostics-configuration}

- Record the board.toml fields, DTS properties and defconfig values used for diagnostics.

### Procedure {#diagnostics-procedure}

- Added read-only probe-elish-device.sh \(FDT magic/GPT signature validation and su fallback\) and boot-elish-safe.sh \(RAM-only fastboot boot wrapper, Windows fastboot path conversion from WSL\); used them for the first device session.

### Development findings {#diagnostics-findings}

- Device probe captured live FDT/GPT and target identity; fastboot boot device photos captured firmware probe, UniXNU menu and stage-1 XNU entry through IOKitBSDInit root-mount panic.
- Documented bootloader unlock/re-lock recovery and safety rules in docs/BOOTLOADER\_SAFETY.md and docs/DEVICE\_DAY\_CHECKLIST.md; real fastboot reports unlocked while Android props are spoofed.

### Completion criteria {#diagnostics-completion}

- Each claimed milestone has a reproducible command, a matching source/image revision and an accessible result.

### Current limits {#diagnostics-limits}

- Device evidence recorded in docs/EVIDENCE.md; probe photos were user-supplied, no repo copy committed.

### Next action {#diagnostics-next_action}

- Keep scripts aligned with target-unit paths and future storage tests.

### Evidence {#diagnostics-evidence}

- `host`: [Probe/wrapper scripts syntax checked and used to read FDT/GPT and send RAM-only boot images via Windows fastboot from WSL.](https://github.com/YifePlayte/UniXNU-elish/blob/0f4a02f5d1be2ef42405d8169bd0d8406f08c69a/docs/EVIDENCE.md)
  Command: <code>scripts/probe-elish-device.sh --serial 9d42c558; scripts/boot-elish-safe.sh boot.img</code>. Revision: `709beb804b26fa5bdbbd5324807382613d01e3cb`.

## cellular {#cellular}

`not-applicable`

### Hardware and dependencies {#cellular-inputs}

- M2105K81AC is the Xiaomi Pad 5 Pro Wi-Fi SKU.

### Configuration {#cellular-configuration}

- No cellular modem, SIM, baseband firmware or cellular data path is configured.

### Procedure {#cellular-procedure}

- Keep enuma/5G modem support out of scope.

### Development findings {#cellular-findings}

- The 5G enuma tablet is a different target.
- board.toml userdata geometry and DRAM values were updated from the connected Wi-Fi target \(serial 9d42c558, 6 GiB/128 GiB\); cellular remains out of scope.

### Completion criteria {#cellular-completion}

- Not applicable to the Wi-Fi SKU.

### Current limits {#cellular-limits}

- Cellular/baseband support is out of scope.

### Next action {#cellular-next_action}

- None.

### Evidence {#cellular-evidence}

Collect evidence using the next action.

</div>
