# Custom WSL2 Kernel for NVIDIA SDK Manager (Jetson Flashing)

This repository documents the process of compiling a custom Linux kernel for WSL2 (Windows Subsystem for Linux) to enable full functionality of the **NVIDIA SDK Manager**.

## 🧐 The Problem

By default, the standard Microsoft WSL2 kernel is optimized for lightness and lacks several drivers required to communicate with and flash NVIDIA Jetson devices (Orin Nano, Orin NX, AGX Orin, etc.).

Specifically, the default kernel is missing:

1.  **RNDIS Host Support:** The Jetson device simulates a USB network card during the flashing process. Without this driver, WSL cannot detect the network interface (`usb0`/`eth1`) exposed by the Jetson.
2.  **NFS Server Support:** The flashing script (`l4t_initrd_flash.sh`) requires an NFS server to transfer the system image to the device.
3.  **USBIP VHCI Driver:** Required for `usbipd-win` to attach USB devices to WSL.

If you try to use SDK Manager in default WSL, you will encounter errors like:

  * `modprobe: FATAL: Module rndis_host not found`
  * `A dependency job for nfs-server.service failed`
  * `usbipd: error: Loading vhci_hcd failed`

## 🛠 Prerequisites

  * **Windows 10 or 11** with WSL2 enabled.
  * **Ubuntu 20.04 or 22.04** installed in WSL.
  * **[usbipd-win](https://github.com/dorssel/usbipd-win)** installed on Windows (to pass USB devices to WSL).

## 🚀 Step-by-Step Compilation Guide

### 1\. Preparation

Open your WSL terminal and install the build dependencies:

```bash
sudo apt update
sudo apt install build-essential flex bison dwarves libssl-dev libelf-dev bc
```

Check your current kernel version:

```bash
uname -r
# Example output: 5.15.153.1-microsoft-standard-WSL2
```

Clone the matching WSL2 Linux Kernel source code (replace the tag with your version):

```bash
git clone https://github.com/microsoft/WSL2-Linux-Kernel.git
cd WSL2-Linux-Kernel
git checkout linux-msft-wsl-5.15.y  # Checkout the branch matching your version
```

### 2\. Kernel Configuration (The Critical Part)

Copy the default config and open the menu:

```bash
cp Microsoft/config-wsl .config
make menuconfig
```

You must enable the following options. **IMPORTANT:** Select them as **Built-in (`<*>`)** by pressing `y`, NOT as Modules (`<M>`). WSL struggles with loading external modules.

#### A. Enable USBIP (For connecting the device)

Go to: `Device Drivers` -\> `USB support` -\> `USB/IP support`

  * `[y] VHCI hcd` (**Crucial**)

#### B. Enable RNDIS Host (For Network Detection)

Go to: `Device Drivers` -\> `Network device support` -\> `USB Network Adapters`

  * Ensure `USB Network Adapters` is `[y]`.
  * Select `[y] Multi-purpose USB Networking Framework`.
  * Select `[y] Host for RNDIS and ActiveSync devices` (**Crucial**).

#### C. Enable NFS Server (For Image Transfer)

Go to: `File systems` -\> `Network File Systems`

  * `[y] NFS server support` (**Crucial**)
  * `[y] NFS server support for NFS version 3`
  * `[y] NFS server support for NFS version 4`

### 3\. Compile the Kernel

Compile the image using all available CPU cores:

```bash
make -j$(nproc) bzImage
```

*This may take 5-10 minutes.*

### 4\. Install the New Kernel

Once compiled, copy the image to your Windows file system (e.g., user profile):

```bash
mkdir -p /mnt/c/Users/YOUR_USERNAME/wsl_kernel
cp arch/x86/boot/bzImage /mnt/c/Users/YOUR_USERNAME/wsl_kernel/bzImage_custom
```

### 5\. Configure WSL to Use New Kernel

Create or edit the `.wslconfig` file in your Windows User directory (`C:\Users\YOUR_USERNAME\.wslconfig`).

Add the following configuration:

```ini
[wsl2]
# Path to your custom kernel (use double backslashes)
kernel=C:\\Users\\YOUR_USERNAME\\wsl_kernel\\bzImage_custom

# Recommended: Assign enough memory/swap for creating large Jetson images
memory=8GB
swap=32GB
```

### 6\. Apply Changes

Open **PowerShell (Admin)** and restart WSL:

```powershell
wsl --shutdown
```

Open WSL again and verify the new kernel:

```bash
uname -r
# Output should show your build time or custom version string
```

## 🎮 Usage with Jetson

1.  Put your Jetson into **Recovery Mode**.
2.  On Windows (Admin PowerShell), attach the device:
    ```powershell
    usbipd list
    usbipd bind --busid <BUSID>
    usbipd attach --wsl --busid <BUSID> --auto-attach
    ```
3.  In WSL, check if the device is recognized:
    ```bash
    lsusb 
    # Should see NVidia Corp.
    ```
4.  Run **SDK Manager** or the command-line flashing script.
      * During the flashing process, the Jetson will reboot and appear as a new USB device (RNDIS).
      * Thanks to the custom kernel, WSL will automatically recognize it as `eth1` or `usb0`.

## ⚠️ Common Troubleshooting

**Issue: `usbipd: error: Loading vhci_hcd failed`**

  * **Fix:** You did not compile `VHCI hcd` as built-in (`<*>`). Re-compile and ensure it is set to `y` in menuconfig.

**Issue: Flashing hangs at `Waiting for target`**

  * **Fix:** Check if the network interface exists (`ip a`). If `eth1`/`usb0` exists but has no IP, assign it manually: `sudo ifconfig eth1 192.168.55.100 up`.

**Issue: `mount: /proc/fs/nfsd: unknown filesystem type 'nfsd'`**

  * **Fix:** NFS server support is missing in the kernel. Re-compile and ensure `NFS server support` is set to `y`.

## License

MIT / References Microsoft WSL2 Kernel License.
