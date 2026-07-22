# Z3735F-linux (e.g., Intel Compute Stick STCK1A32WFC)

Boot a 64-bit Linux OS on an [Intel(R) Atom(TM) CPU Z3735F](http://ark.intel.com/products/80274/Intel-Atom-Processor-Z3735F-2M-Cache-up-to-1_83-GHz) (Bay Trail) device that comes with a 32-bit UEFI.

## The Problem
Many devices like the Intel Compute Stick (STCK1A32WFC) feature a 64-bit Atom processor (Z3735F). However, manufacturers often ship these devices with a 32-bit UEFI and a 32-bit Operating System (like Windows 32-bit). Because of the 32-bit UEFI limitation, standard 64-bit OS installers will fail to boot, leaving the device seemingly stuck with a 32-bit OS and artificially limited capabilities.

## The Solution
Although the UEFI is 32-bit, the CPU architecture is fully 64-bit capable. By leveraging a custom-built 32-bit GRUB2 EFI bootloader (`grub2ia32.efi`), we can bridge this gap.
- The 32-bit EFI shell can load the 32-bit GRUB2 application.
- GRUB2, running as a 32-bit application, has the ability to load and execute a 64-bit Linux kernel.
- Once the 64-bit kernel takes over, you have a fully functional 64-bit operating system.

This repository provides pre-built binaries, configuration files for the Linux kernel and Buildroot, and instructions to help you accomplish this.

## Files in this Repository
* **`grub2ia32.efi` / `grub2ia_full.efi`**: Pre-built 32-bit GRUB2 EFI payloads capable of booting a 64-bit Linux kernel.
* **`config`**: A Linux kernel `.config` file tailored for this device. Includes necessary drivers for Bay Trail, such as Wi-Fi and Bluetooth.
* **`defconfig` / `busybox.config`**: Configuration files for building a minimal root filesystem and toolchain using [Buildroot](https://buildroot.org/).
* **`messages`**: Sample `dmesg` / kernel log output from a successful 64-bit boot using these configurations.

## Step-by-Step Guide

### 1. Preparing GRUB2 (EFI Payload)
You can either use the provided `grub2ia32.efi` in this repository, or build it yourself on a Linux machine with `grub-efi-ia32-bin` installed:

```bash
# Build the 32-bit EFI payload
$ grub-mkimage -C xz -o grub2ia32.efi -O i386-efi -p /usr/lib/grub/i386-efi/*.mod

# Verify the file type
$ file grub2ia32.efi
grub2ia32.efi: PE32 executable (EFI application) Intel 80386 (stripped to external PDB), for MS Windows
```

### 2. Copying the Payload to the Device
You must place this `grub2ia32.efi` file onto a partition that the device's EFI shell can read (typically a FAT32 EFI System Partition, but sometimes NTFS is supported depending on the firmware).

If you are setting this up over a network from another machine, you might mount the destination and copy it:
```bash
# Example of mounting a Windows share and copying the file
mount.cifs //192.168.1.X/myefi /mnt/cifs -o username=YOUR_USER,password=YOUR_PASS,file_mode=0777,dir_mode=0777
mv grub2ia32.efi /mnt/cifs/

# Example of mounting an NFS share and copying the file
mount -t nfs 192.168.1.X:/path/to/myefi /mnt/nfs
mv grub2ia32.efi /mnt/nfs/
```

### 3. Loading GRUB2
1. Boot up the Intel Compute Stick (or similar device) and enter the BIOS/UEFI setup.
2. Disable Secure Boot if it is enabled.
3. Launch the **Internal EFI Shell**.
4. In the EFI shell, navigate to the filesystem where you placed the file (e.g., `fs0:`).
5. Execute the payload by entering its path:
   ```text
   fs0:\path\to\grub2ia32.efi
   ```

### 4. Booting Linux
Once GRUB2 loads, you will be presented with a GRUB prompt (or a menu if you have a `grub.cfg` file alongside the efi file). From here, you can point GRUB to your 64-bit Linux kernel and initrd/rootfs.

To automate the boot process, you should place a `grub.cfg` file in the same directory as the EFI payload (e.g., inside `\EFI\BOOT\` or similar, depending on your setup). This file instructs GRUB on where to find the kernel and how to boot it, skipping the manual prompt.

Here is an example `grub.cfg` file:
```text
set default=0
set timeout=5

menuentry "Linux 64-bit" {
    # Using UUIDs is recommended to reliably identify partitions
    search --no-floppy --fs-uuid --set=root <YOUR_PARTITION_UUID>

    # Specify the path to your 64-bit kernel and root partition
    linux /boot/vmlinuz root=UUID=<YOUR_PARTITION_UUID> ro quiet

    # Specify the path to your initramfs
    initrd /boot/initrd.img
}
```
*Note: You can find your partition UUIDs by running `blkid` on a Linux system.*

If you don't have a `grub.cfg`, you can still boot manually from the GRUB prompt. For example:
```text
grub> linux (hd0,gpt3)/vmlinuz root=/dev/mmcblk0p3 ro
grub> initrd (hd0,gpt3)/initrd.img
grub> boot
```

### 5. Custom Kernel and Rootfs
Historically, to fully support the hardware on these devices (like the Realtek/Broadcom wireless, Audio, and proper power management), a custom kernel compilation was often required.
- You can use the included `config` file with older Linux Kernel sources (e.g., version 4.5.7 as originally referenced in the configurations) to build a compatible 64-bit kernel.
- Use the included `defconfig` and `busybox.config` with [Buildroot](https://buildroot.org/) to generate a lightweight, custom root filesystem if you want a minimal installation.

**Modern Kernel Support (2020s and beyond):**
In recent years, support for Intel Atom Bay Trail (Z3735F) hardware has vastly improved in the mainline Linux kernel. If you are using a modern distribution with a recent kernel (e.g., Linux 5.15, 6.x or newer), you likely no longer need a heavily customized kernel for basic functionality.
- **Audio and Wi-Fi:** Mainline kernels now include built-in drivers that support the audio stack and Broadcom/Realtek wireless chips used in these devices.
- **Firmware:** While the drivers are in the kernel, you *will* still need the proprietary firmware files (such as `brcmfmac` for Broadcom Wi-Fi and Bluetooth). These are usually provided by the `linux-firmware` package in most major distributions (Ubuntu, Debian, Fedora, Arch Linux).
- **Distribution Installers:** Several modern distributions (like Debian and Ubuntu derivatives) now offer ISOs that include the 32-bit UEFI bootloader out-of-the-box (`bootia32.efi`), bypassing the need to manually build GRUB, though this repository remains useful for specialized builds or environments where such support is lacking.
