# Flash JetPack 6.2.1 to Jetson Orin Nano Super NVMe from WSL2

A practical recovery guide for Windows users who need to reset an NVIDIA Jetson Orin Nano Super Developer Kit without a native Ubuntu PC.

**Result:** One successful NVMe flash and normal operation were reported on December 16, 2026. This is a community case study, not an official NVIDIA procedure or a promise that other configurations will work.

> [!WARNING]
> NVIDIA's [manual WSL SDK Manager documentation](https://docs.nvidia.com/sdk-manager/wsl-systems/index.html) lists external-storage flashing as unsupported. The procedure below is an unofficial workaround for JetPack 6.2.1. A flash can erase the selected disk and update boot firmware. Back up your files, confirm the target board and disk, and use native Ubuntu if this workflow is unreliable.

## Why this guide exists

The initial flash failed because the Jetson changed USB identity and the standard WSL kernel lacked `rndis_host`. After building a compatible kernel, the flash reached SSH and storage writing. The microSD card then failed with low-level I/O errors; selecting NVMe triggered an SDK Manager GUI stall. Running NVIDIA's CLI flashing utility directly finally worked.

The guide combines these separate failure modes into one reproducible diagnostic sequence.

## Tested configuration

| Component | Reported setup |
|---|---|
| Hardware | NVIDIA Jetson Orin Nano Super 8 GB Developer Kit |
| Starting firmware | Jetson Linux 36.4 generation |
| Host | Windows, WSL2 Ubuntu 22.04 x86_64 |
| SDK Manager | Linux package 26.1.0-14392 |
| JetPack selected | 6.2.1 ([Jetson Linux R36.4.4](https://developer.nvidia.com/embedded/jetpack-sdk-621)) |
| Original WSL kernel | `6.18.58.1-microsoft-standard-WSL2` |
| Custom WSL kernel | `6.18.58.1-microsoft-WSL2-jetson+` |
| USB networking | `CONFIG_USB_NET_RNDIS_HOST=m` |
| Target storage | 512 GB NVMe (`/dev/nvme0n1` on the Jetson) |
| USB identities observed | APX `0955:7523` → Linux for Tegra `0955:7035` |
| Result | CLI flash successful; user confirmed normal operation |

Exact WSL app and USBIPD versions, kernel source commit, and final installed SDK package versions were not recorded. This is a single successful configuration, not a compatibility matrix.

## 1. Prepare the host

In **Windows PowerShell**:

```powershell
wsl -l -v
wsl --version
usbipd --version
# If usbipd-win is not installed:
winget install --exact dorssel.usbipd-win
```

Use Ubuntu 22.04 under WSL2. Download the Ubuntu x86_64 SDK Manager `.deb` from [NVIDIA](https://developer.nvidia.com/nvidia-sdk-manager). Copy the downloaded installer to your Linux home directory, then run in **WSL Ubuntu**:

```bash
sudo apt update
sudo apt install ./sdkmanager_26.1.0-14392_amd64.deb
sudo apt install usbutils sshpass netcat-openbsd
sdkmanager --version
sdkmanager
```

Use the actual package filename if it differs. Select **Jetson Orin Nano (8GB Developer Kit version)**, not the production module, and **JetPack 6.2.1**. Prepare the Jetson Linux BSP with SDK Manager; host SDK components are unnecessary for this recovery. Keep the extracted `Linux_for_Tegra` directory and allow image preparation to finish.

## 2. Check RNDIS and prepare the WSL kernel

Run in WSL:

```bash
uname -r
zcat /proc/config.gz | grep -E 'CONFIG_USB_(USBNET|NET_RNDIS_HOST|NET_CDCETHER)|CONFIG_(NFSD|NFS_FS|IPV6)='
sudo modprobe rndis_host
sudo modprobe nfsd
```

If the drivers are available, do not rebuild unnecessarily. In the successful case the stock kernel had `# CONFIG_USB_NET_RNDIS_HOST is not set`. A [custom kernel build and installation guide](docs/custom-wsl-kernel.md) records how it was corrected.

## 3. Attach the Jetson in Force Recovery Mode

Power off the Jetson, connect the dedicated power supply and a data-capable USB-C cable according to the [developer kit BSP setup guide](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/setup_bsp.html). Enter Force Recovery Mode with the correct recovery pins for the board, then remove the recovery jumper after entering recovery. Do not remove storage while powered on.

Use **administrator PowerShell**:

```powershell
usbipd list
usbipd policy list
# Add these only if equivalent rules do not already exist:
usbipd policy add --effect allow --operation AutoBind --hardware-id 0955:7523
usbipd policy add --effect allow --operation AutoBind --hardware-id 0955:7035
# Replace 2-2 with the actual NVIDIA APX BUSID:
usbipd bind --busid 2-2 --force
usbipd attach --wsl --busid 2-2 --auto-attach
```

Use a USBIPD version supporting these commands (NVIDIA recommends 4.3.0 or newer). Leave the auto-attach console running. AutoBind allows sharing a new identity; auto-attach by itself cannot guarantee sharing it. If RNDIS appears as `Not shared`, bind and attach its current BUSID in a separate administrator console, **only if it is not already attached**. Do not detach an actively communicating device.

In WSL, confirm `lsusb` shows `0955:7523`.

## 4. Flash directly to the NVMe SSD

If the GUI is stuck at `Flash Pending` around WSL warning scripts and no flash processes are running, close SDK Manager. Do not run two flashes at once. On a fresh attempt, power off before removing a failing microSD card; leave the intended NVMe installed.

In WSL, navigate to the **prepared BSP**:

```bash
cd ~/nvidia/nvidia_sdk/JetPack_6.2.1_Linux_JETSON_ORIN_NANO_TARGETS/Linux_for_Tegra
ls -l nvsdkmanager_flash.sh
lsusb
```

The BSP path may differ. If the NVIDIA script or prepared rootfs is missing, finish SDK Manager preparation or follow the [R36.4.4 flashing guide](https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/SD/FlashingSupport.html) and its prerequisites.

> [!CAUTION]
> The next command is destructive. It targets the Jetson's NVMe disk, not a Windows/WSL host disk. Confirm the disk designation and preserve needed data. In this case the Jetson had only one NVMe device, enumerated as `nvme0n1`.

```bash
sudo ./nvsdkmanager_flash.sh --storage nvme0n1p1
```

This was the successful command. It uses NVIDIA's documented convenience script rather than modifying or disabling SDK Manager's warning code. Do not run it again after success.

Monitor in a separate WSL terminal:

```bash
watch -n 1 'lsusb; echo; lsusb -t; echo; ip -6 -br addr'
```

Expected sequence (device IDs and interface names can vary on different hardware):

```text
APX (0955:7523)
  -> USB re-enumeration (0955:7035)
  -> rndis_host binds to interfaces
  -> IPv6 + SSH ready
  -> GPT creation / partition writes
  -> Flash is successful
  -> Reboot device
```

Do not interrupt the actual storage write. The flash can take time; use the live logs, not just the GUI progress indicator.

## 5. Boot and verify

Complete Ubuntu's first-boot setup on the Jetson (the successful direct command did not specify OEM pre-configuration). If needed, remove the recovery jumper and use a DisplayPort monitor and keyboard.

Run these commands **on the Jetson after normal boot**, not on WSL:

```bash
cat /etc/nv_tegra_release
findmnt -no SOURCE /
lsblk
df -h /
sudo nvbootctrl dump-slots-info
sudo nvpmodel -q --verbose
dpkg -l | grep nvidia-jetpack
```

For this BSP, the expected release is R36 revision 4.4 and the root filesystem should be backed by NVMe. The OS flash alone does not establish that every JetPack SDK library was installed. If remaining components are needed:

```bash
sudo apt update
apt-cache policy nvidia-jetpack
# Install only after verifying the candidate and dependencies match your intended release.
sudo apt install nvidia-jetpack
```

Avoid blindly upgrading if you need to retain exact JetPack 6.2.1 compatibility. The user confirmed the board worked; the actual post-boot verification output was not retained.

## Further reading

- [Custom WSL kernel: build, install, verify and roll back](docs/custom-wsl-kernel.md)
- [Troubleshooting by error and flashing stage](docs/troubleshooting.md)
- [Redacted observations from the successful session](docs/field-report.md)
- [Contributing compatibility results](CONTRIBUTING.md)

## References and related work

- [NVIDIA: SDK Manager for WSL systems](https://docs.nvidia.com/sdk-manager/wsl-systems/index.html)
- [NVIDIA: JetPack 6.2.1 release](https://developer.nvidia.com/embedded/jetpack-sdk-621)
- [NVIDIA: Jetson Linux R36.4.4 flashing support](https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/SD/FlashingSupport.html)
- [Microsoft: WSL custom kernel configuration](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
- [Microsoft: WSL2 Linux kernel source](https://github.com/microsoft/WSL2-Linux-Kernel)
- [usbipd-win](https://github.com/dorssel/usbipd-win)
- [Seeed Studio: Flash JetPack with WSL2](https://wiki.seeedstudio.com/ai_robotics_flash_jetpack_with_wsl2/)
- [NVIDIA forum: initrd flash timeout](https://forums.developer.nvidia.com/t/jetson-orin-nano-flash-timeout-on-wsl2/323489)
- [NVIDIA forum: SDK Manager hangs at WSL detection](https://forums.developer.nvidia.com/t/jetson-orin-nano-flash-from-wsl2-fails-hangs-at-systemd-detect-virt/357106)

This repository contains original documentation and redacted excerpts, not NVIDIA binaries or a redistributed Linux kernel. NVIDIA, Jetson, and JetPack are names of their respective owners; this project is independent and unaffiliated.
