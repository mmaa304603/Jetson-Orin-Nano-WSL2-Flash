# Custom WSL2 kernel for Jetson initrd flashing

[Back to the main guide](../README.md)

The WSL host kernel is separate from the ARM64 kernel that will run on the Jetson. The reported stock WSL kernel had RNDIS disabled; the working custom kernel exposed it as a loadable module. These build commands reconstruct the session. The exact source commit was not captured and the historical 6.18.58.1 tag could not be independently retrieved during publication preparation. Verify the source ref before building.

## 1. Confirm the requirement

In WSL:

```bash
uname -r
zcat /proc/config.gz | grep -E 'CONFIG_USB_(USBNET|NET_RNDIS_HOST|NET_CDCETHER)|CONFIG_(NFSD|NFS_FS|IPV6)='
```

RNDIS may be `y` (built in) or `m` (module). If it is already usable, skip this rebuild. In the reported case USB networking and CDC Ethernet existed, but RNDIS did not.

## 2. Build in the Linux filesystem

Stop any SDK Manager flash first.

```bash
cd ~
sudo apt update
sudo apt install -y build-essential flex bison dwarves libssl-dev \
    libelf-dev libncurses-dev cpio qemu-utils rsync git bc
```

Inspect [Microsoft's source and build README](https://github.com/microsoft/WSL2-Linux-Kernel). Select the correct release ref for your installed kernel family. The historical session instructions used `linux-msft-wsl-6.18.58.1`; the following command checks for both a tag and branch. If no match is returned, choose and verify an actual compatible release before proceeding.

```bash
git ls-remote https://github.com/microsoft/WSL2-Linux-Kernel.git \
    refs/tags/linux-msft-wsl-6.18.58.1 refs/heads/linux-msft-wsl-6.18.58.1
```

If that ref exists:

```bash
git clone --depth 1 --branch linux-msft-wsl-6.18.58.1 \
    https://github.com/microsoft/WSL2-Linux-Kernel.git
cd WSL2-Linux-Kernel
git rev-parse HEAD
zcat /proc/config.gz > .config
scripts/config --enable USB_USBNET
scripts/config --enable USB_NET_CDCETHER
scripts/config --enable USB_NET_RNDIS_HOST
scripts/config --enable NFS_FS
scripts/config --enable NFSD
scripts/config --enable IPV6
scripts/config --set-str LOCALVERSION "-microsoft-WSL2-jetson"
scripts/config --disable LOCALVERSION_AUTO
make olddefconfig
grep -E '^CONFIG_(USB_USBNET|USB_NET_(CDCETHER|RNDIS_HOST)|NFS_FS|NFSD|IPV6)=' .config
make -j"$(nproc)"
```

Ensure the final configuration has RNDIS enabled. If using modules, the matching modules must be built and installed. The reported successful build ended with RNDIS=m. If an existing source tree contains your build, reuse it rather than cloning over it. If memory is limited, reduce parallel jobs; interrupted builds can usually resume with make.

## 3. Package and keep the matching artifacts

Follow the build README at your checked-out commit. The newer Microsoft packaging flow used in the runbook is:

```bash
cd ~/WSL2-Linux-Kernel
make INSTALL_MOD_PATH="$PWD/modules" modules_install
make headers_install INSTALL_HDR_PATH="$PWD/headers"
make -C tools/perf NO_JEVENTS=1 NO_JVMTI=1 \
    NO_LIBTRACEEVENT=1 install DESTDIR="$PWD/perf" prefix=/
./Microsoft/scripts/gen_artifacts_vhdx.sh \
    "$PWD/modules" "$PWD/headers" "$PWD/perf" \
    "$(make -s kernelrelease)" modules.vhdx
ls -lh arch/x86/boot/bzImage modules.vhdx
```

If your older release supplies a different packaging script (such as `gen_modules_vhdx.sh`), follow that exact release's README instead. Stop on build errors. Do not mix a kernel and modules VHDX from different builds.

Copy to Windows. Replace the placeholder with your actual Windows username:

```bash
cd ~/WSL2-Linux-Kernel
WIN_HOME="/mnt/c/Users/<WindowsUser>"
mkdir -p "$WIN_HOME/wsl-kernel"
cp arch/x86/boot/bzImage "$WIN_HOME/wsl-kernel/bzImage"
cp modules.vhdx "$WIN_HOME/wsl-kernel/modules.vhdx"
sha256sum "$WIN_HOME/wsl-kernel/"{bzImage,modules.vhdx}
```

Save the source commit and checksums locally alongside the artifacts. If copying fails with "cannot stat" after restarting WSL, check the working directory and artifact existence; shutting down WSL does not normally delete build files.

## 4. Switch WSL2 to the custom kernel

In PowerShell, back up your existing `.wslconfig` if present:

```powershell
if (Test-Path "$env:USERPROFILE\.wslconfig") {
    Copy-Item "$env:USERPROFILE\.wslconfig" "$env:USERPROFILE\.wslconfig.pre-jetson"
}
notepad "$env:USERPROFILE\.wslconfig"
```

Merge these keys into the existing `[wsl2]` section. Replace the placeholder; do not create duplicate sections.

```ini
[wsl2]
kernel=C:\\Users\\<WindowsUser>\\wsl-kernel\\bzImage
kernelModules=C:\\Users\\<WindowsUser>\\wsl-kernel\\modules.vhdx
```

The settings apply to all WSL2 distributions. Save work in all of them before restarting:

```powershell
wsl --shutdown
wsl
```

In WSL:

```bash
uname -r
zcat /proc/config.gz | grep CONFIG_USB_NET_RNDIS_HOST
sudo modprobe rndis_host
sudo modprobe nfsd
sudo modprobe nfs
lsmod | grep -E 'rndis|cdc_ether|usbnet|nfs'
```

If RNDIS is a module and modprobe fails, check `modinfo rndis_host` and the matching modules directory. If it is built in, check its configuration and binding when the Jetson appears. Built-in NFS drivers might not show in lsmod. Successful modprobe is not proof that NFS export or SSH is working; the flash logs verify those stages.

## 5. Revert after recovery

Preserve the working custom kernel, VHDX, source/config, and a copy of the working `.wslconfig`. For normal WSL use, remove the two custom kernel entries or restore the original configuration, retaining other settings. Run `wsl --shutdown` and reopen your distribution; confirm `uname -r` reports the Microsoft standard kernel.

This does not uninstall Ubuntu or SDK Manager or erase its files. Custom kernels require manual maintenance, so restoring Microsoft's normal update path is recommended for daily use. Switch back to the custom kernel only if you need it again.

[Microsoft WSL configuration documentation](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
