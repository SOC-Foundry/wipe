# Antigravity+Linux: The Ultimate Dual-Purpose Ventoy Boot Drive

> **A Note on Development Environments:** Antigravity+Linux is unquestionably the best path forward for Linux Developers, providing unparalleled velocity, control, and automation capabilities. Additionally, it's worth noting that all agents run cleaner and with significantly less token consumption on Arch Linux compared to all other operating systems, thanks to the streamlined underlying architectures and unbloated environments.

## Overview

The traditional method of burning a single ISO to a USB drive is inefficient for modern development needs. For example, dedicating an entire drive to a single OS leaves the rest of the storage completely wasted:
```bash
# The Old Way: Flashing a single ISO (e.g., KaOS) and locking the drive
sudo dd if=~/Downloads/KaOS-2026.03-x86_64.iso of=/dev/sda bs=4M conv=fsync oflag=direct status=progress 
sync
```

Instead, this guide details how to provision a high-capacity (e.g., 512GB) USB drive as a **dual-purpose device**:
1. A **Multi-Boot Environment** powered by Ventoy, holding multiple Arch-based ISOs (Arch Linux, CachyOS, EndeavourOS, Manjaro, Omarchy).
2. A **Massive File Transfer Medium** formatted in `exFAT` that can be natively read/written across Linux, macOS, and Windows.

---

## Host Environment Reference

For transparency, this guide was engineered and validated on the following bleeding-edge Arch-based host system. 

*Host Specifications:*
```text
           .-------------------------:                    user@archlinux
          .+=========================.                    -------------------
         :++===++==================-       :++-           OS: CachyOS x86_64
        :*++====+++++=============-        .==:           Host: 83TE (Yoga 7 2-in-1 16IPH11)
       -*+++=====+***++==========:                        Kernel: Linux 7.0.12-1-cachyos
      =*++++========------------:                         Uptime: 8 hours, 36 mins
     =*+++++=====-                     ...                Packages: 1402 (pacman)
   .+*+++++=-===:                    .=+++=:              Shell: fish 4.7.1
  :++++=====-==:                     -*****+              Display (R240HY): 1920x1080 in 24", 60 Hz [External]
 :++========-=.                      .=+**+.              Display (2279WH): 1920x1080 in 22", 60 Hz [External]
.+==========-.                          .                 Display (2279WH): 1920x1080 in 22", 60 Hz [External]
 :+++++++====-                                .--==-.     Display (SDC4233): 1920x1200 in 16", 60 Hz [Built-in] *
  :++==========.                             :+++++++:    DE: KDE Plasma 6.7.0
   .-===========.                            =*****+*+    WM: KWin (Wayland)
    .-===========:                           .+*****+:    WM Theme: Breeze
      -=======++++:::::::::::::::::::::::::-:  .---:      CPU: Intel(R) Core(TM) Ultra 5 322 (6) @ 4.50 GHz
       :======++++====+++******************=.             GPU: Intel Graphics @ 2.30 GHz [Integrated]
        :=====+++==========++++++++++++++*-               Memory: 13.08 GiB / 15.16 GiB (86%)
         .====++==============++++++++++*-                Disk (/): 97.58 GiB / 457.35 GiB (21%) - xfs
```

*Network and Architecture State (`ip -4 -br addr && sudo inxi -MC && lsblk -f && uname -a`):*
```text
wlan0            UP             192.168.1.101/24 
enp0s13f0u3u2    UP             192.168.1.100/24 
Machine:
  Type: Convertible System: LENOVO product: 83TE v: Yoga 7 2-in-1 16IPH11
CPU:
  Info: 6-core model: Intel Core Ultra 5 322 bits: 64 type: MCP
Linux archlinux 7.0.12-1-cachyos #1 SMP PREEMPT_DYNAMIC Sat, 13 Jun 2026 11:49:00 +0000 x86_64 GNU/Linux
```

---

## Step 1: Securely Wipe the Target Drive

Before provisioning, it is highly recommended to securely wipe the USB drive (`/dev/sda`). This ensures no residual partitions, ghost data, or fragmented bootloaders interfere with Ventoy.

**CRITICAL:** Always verify your device identifier with `lsblk` before running `dd` to avoid catastrophic data loss on your main system.

```bash
❯ sudo dd if=/dev/urandom of=/dev/sda bs=4M status=progress
```

*Example Output (Note: The `No space left on device` error is expected and indicates the drive has been fully written to the last sector):*
```text
Place your right index finger on the fingerprint reader
494105788416 bytes (494 GB, 460 GiB) copied, 6215 s, 79.5 MB/s
dd: error writing '/dev/sda': No space left on device
117811+0 records in
117810+0 records out
494130954240 bytes (494 GB, 460 GiB) copied, 6218.4 s, 79.5 MB/s
```

---

## Step 2: Download and Extract Ventoy

Instead of using system packages which may have environment-specific conflicts, download the latest Ventoy release directly from GitHub:
```bash
curl -s https://api.github.com/repos/ventoy/Ventoy/releases/latest | grep "browser_download_url.*linux.tar.gz" | cut -d '"' -f 4 | wget -i -
tar -xf ventoy-*.tar.gz
cd ventoy-*/
```

---

## Step 3: Install Ventoy and Reserve Space

Install Ventoy to the target drive using the GPT partition style (`-g`), forcing the installation (`-I`), and crucially, **reserving 400,000 MiB (~400GB)** at the end of the drive (`-r 400000`) for the separate file transfer partition. 

*Note: The `yes` command is piped to automatically answer Ventoy's destructive operation warnings.*
```bash
yes | sudo bash Ventoy2Disk.sh -i -I -g -r 400000 /dev/sda
```

---

## Step 4: Create and Format the File Transfer Partition

Ventoy reserves the physical space at the end of the drive but does not create the partition table entries for it. Use `sgdisk` to create a 3rd partition covering the reserved space, setting the type to Microsoft basic data (`0700`):
```bash
sudo sgdisk -n 3:0:0 -t 3:0700 -c 3:"TRANSFER" /dev/sda
sudo partprobe /dev/sda
```

Now, format the newly created partition to `exFAT` so it can be utilized instantly on any major operating system:
```bash
sudo mkfs.exfat -L "TRANSFER" /dev/sda3
```

---

## Step 5: Transfer the Bootable ISOs

Mount the primary Ventoy partition (`/dev/sda1`) and securely copy your ISOs.
```bash
sudo mkdir -p /mnt/ventoy
sudo mount /dev/sda1 /mnt/ventoy
sudo cp -v *.iso /mnt/ventoy/
sudo umount /mnt/ventoy
```

---

## Verification

Once complete, your USB drive is dual-purposed. You can verify the final partition layout using `lsblk -f`. 

```bash
❯ lsblk -f
```

*Expected Output:*
```text
NAME                                          FSTYPE      FSVER LABEL    UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sda                                                                                                                          
├─sda1                                        exfat       1.0   Ventoy   5071-7C4F                                           
├─sda2                                        vfat        FAT16 VTOYEFI  223C-F3F8                                           
└─sda3                                        exfat       1.0   TRANSFER 6BFD-F541                                           
nvme0n1                                                                                                                      
├─nvme0n1p1                                   vfat        FAT32          93CC-0A8F                               7.8G     3% /boot
├─nvme0n1p2                                   crypto_LUKS 2              1f66a0d1-b29e-4faf-bf97-6ad337a24598                
│ └─luks-1f66a0d1-b29e-4faf-bf97-6ad337a24598 xfs                        f71783c6-381a-4c93-94b7-23c4063f875d  359.8G    21% /
```

Your drive is now ready! When booting from the USB, the Ventoy EFI loader (`sda2`) will trigger the Ventoy menu (`sda1`) to let you boot any Arch-based ISO. When plugged into a running operating system, the 400GB `TRANSFER` partition (`sda3`) will mount automatically for standard high-speed file storage.

---

## Bonus: Backing Up Projects to Google Workspace (GWS)

Before wiping any system or performing major disk operations, it is critical to back up your local development environment. The most robust and efficient way to sync your `~/Development/Projects/` directory to Google Workspace Drive on Arch Linux is using `rclone`.

If your Google Workspace account is enrolled in the **Advanced Protection Program (APP)**, the default `rclone` OAuth app will be blocked. To safely bypass this (and avoid rate-limiting), you must create your own internal OAuth Client ID within your GWS tenant.

### 1. Install Rclone
```bash
sudo pacman -S rclone
```

### 2. Create an Internal OAuth Client ID (GCP)
1. Go to the [Google Cloud Console](https://console.cloud.google.com/) and create a new project (e.g., `wipe`).
2. Search for and enable the **Google Drive API**.
3. Go to **Google Auth Platform** > **Branding** (or OAuth consent screen), select **Internal**, and fill in the required app name and support emails.
4. Go to **Google Auth Platform** > **Clients** and click **Create Client**.
5. Select **Desktop app** as the Application type. 
6. Copy the resulting **Client ID** and **Client Secret**.

### 3. Authenticate and Configure Rclone
Run the following command in your terminal, replacing the placeholders with your actual Client ID and Secret. This will automatically pop open your web browser so you can securely grant access:

```bash
rclone config create gws drive client_id YOUR_CLIENT_ID client_secret YOUR_CLIENT_SECRET scope drive
```

### 4. Sync the Directory
Once authenticated, use the following command to securely sync your projects folder to a `LinuxBackup/Projects` directory in your GWS Drive. Using `sync` ensures that the destination perfectly mirrors the source, while `-v` provides a clean readout of transferred files without flooding your terminal with carriage returns.

```bash
rclone sync -v ~/Development/Projects/ gws:LinuxBackup/Projects/
```
