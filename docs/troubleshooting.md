# Troubleshooting by stage

[Back to the main guide](../README.md)

| Symptom | Likely stage | Next check |
|---|---|---|
| `No Jetson device found`, `Parsing boardid failed` | Recovery device missing | Windows usbipd list; WSL lsusb; verify APX and recovery mode |
| APX disconnects; BUSID unavailable | USB transition | Look for 0955:7035 on Windows; bind if Not shared; check lsusb inside WSL |
| 7035 appears but `Driver=` is empty | Host USB network driver | Check RNDIS config and modprobe; use a compatible kernel |
| `Waiting for target to boot-up` / initrd timeout | Boot, USB or IPv6 | Check RNDIS, interface address, route, then SSH |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | SSH trust | Independently verify target host key first; remove only stale verified entry |
| `Input/output error` on mmcblk0 | Target storage access | Test the microSD in another reader and check target dmesg |
| `Flash Pending` at WSL warning | SDK Manager GUI | Check dialog and processes; if no active flash, use CLI |
| `Depends on failed component` | Downstream SDK packages | Fix OS flash before retrying the SDK components |

## Recovery and USB identity

APX enumerates before the initial boot files are transferred. When the temporary Linux kernel boots, the device may re-enumerate as a USB Ethernet gadget. In the documented case these were 0955:7523 and 0955:7035 respectively. A persistent APX binding does not establish that the latter is shared.

In Windows:

```powershell
usbipd list
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -match 'VID_0955' }
```

In WSL:

```bash
lsusb
lsusb -t
sudo dmesg | tail -n 60
```

If Windows sees no NVIDIA device at all, attaching the old BUSID repeatedly cannot help. Allow the boot transition; if the flash has timed out and the device never returns, use the board's serial console to diagnose boot problems and check the cable and power supply. Never reboot or detach during active storage writes.

If the new device is Not shared, bind its actual BUSID and attach. AutoBind does not force-bind every device. Do not add permissive global auto-bind rules; the two narrow VID:PID policies are sufficient examples. Remove only rules you created when no longer needed, using the policy help and list output.

## USB Ethernet, IPv6 and SSH

NVIDIA's [R36.4.4 guide](https://docs.nvidia.com/jetson/archives/r36.4.4/DeveloperGuide/SD/FlashingSupport.html#flashing-with-initrd) describes the NFS/SSH transport in the fc00:1:1::/48 range.

```bash
sudo modprobe rndis_host
lsusb -t
ip -br link
ip -6 -br addr
ip -6 route get fc00:1:1::2
ping -6 -c 4 -W 2 fc00:1:1::2
nc -6 -vz -w 5 fc00:1:1::2 22
```

The observed WSL source address was fc00:1:1::1/64 on a USB Ethernet interface, and the target replied at fc00:1:1::2. Do not assign arbitrary addresses to unidentified interfaces. If the driver is missing, [build or install a compatible host kernel](custom-wsl-kernel.md).

When debugging a failed flash, the NVIDIA script may provide an initrd root SSH login:

```bash
ssh -6 -vv -o ConnectTimeout=10 root@fc00:1:1::2
```

Use the temporary credentials documented by the local flash utility; they are not your normal Jetson login. A new initrd can present a different host key. Confirm this is your directly connected target and independently verify its fingerprint using trusted target-side access before clearing an obsolete known_hosts entry:

```bash
ssh-keygen -R fc00:1:1::2
ssh -6 root@fc00:1:1::2
```

Do not globally disable SSH host-key checking. Cleanup may remove the network or stop the server after a failed flash.

Mobile Hotspot, VPN and WSL DNS errors were observed earlier, but they were not established as the root cause. If necessary, disable Mobile Hotspot or VPN during diagnosis without disabling Windows ICS or the firewall wholesale. Check NFS services and firewall rules only if actual NFS/SSH failures persist. The duplicate rpcbind and incompatible iptables filter notices in the session were not proven root causes.

## Storage I/O errors

These messages came from the Jetson itself, before and during GPT writes:

```text
mmcblk0: unable to read partition table
Error: Input/output error during read on /dev/mmcblk0
Error: Input/output error during write on /dev/mmcblk0
```

From the Jetson's temporary SSH shell, read-only checks:

```bash
lsblk
dmesg | grep -Ei 'mmc|sdhci|I/O error|timeout|crc'
blockdev --getsize64 /dev/mmcblk0
dd if=/dev/mmcblk0 of=/dev/null bs=1M count=16
```

Stop a stalled read. The command does not write to the card. Read errors at raw sector 0 can indicate media, contact, slot or controller problems rather than just a bad filesystem. A quick GPT/FAT32 format in Rufus does not prove every sector is healthy. Use a known-good card or an independent read/write verification test, after backup; full write tests can be destructive. The observed 32 GB card was also smaller than NVIDIA's recommended 64 GB SD-card capacity. This card was not established to be defective independently of the slot.

The reported solution used the already-present NVMe SSD. The SSD's existing partitions did not establish its contents; a backup and explicit decision to erase are needed before selecting it. See the [main flash command](../README.md#4-flash-directly-to-the-nvme-ssd).

## Flash Pending: GUI stalled before NVMe writes

In the reported case, the last logs named:

```text
NV_PRE_FLASH_IN_VM_NATIVE_WSL_MODAL.sh
NV_WSL_EXTERNAL_STORAGE_WARNING_MODAL.sh
systemd-detect-virt
wsl
command finished successfully
```

The warning script tested for WSL plus NVMe/USB storage and returned success. This indicated a warning condition, not a failed disk. No flash process was running and APX was still visible.

Check for hidden GUI dialogs and active processes:

```bash
ps -eo pid,etime,%cpu,args | grep -E \
    'nvsdkmanager_flash|l4t_initrd_flash|tegraflash|mksparse' | grep -v grep
lsusb
```

If there is no active flash, cancel the stalled GUI and use the vendor CLI as documented in the main guide. Do not change warning scripts to suppress their checks. If storage writes are active, do not cancel merely because the UI is slow.

## After successful flash

A GPT expansion notice is not automatically an error. The actual log reported flash success and reboot. A second flash command then failed to find APX because the target had exited recovery, which did not negate the earlier success. Verify normal boot and root disk before attempting any additional flash.
