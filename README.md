# Mini NAS with Raspberry Pi Zero and USB Drive

This project demonstrates how I built a lightweight NAS (Network Attached Storage) using a **Raspberry Pi Zero** and a **USB flash drive**. The goal was to create a low-cost, simple file server accessible over the local network.

---

## Hardware Used

* Raspberry Pi Zero (with WiFi enabled)
* USB flash drive (storage)
* MicroSD card (with Raspberry Pi OS Lite)
* Micro-USB power supply

---

## Steps

### 1. Flash Raspberry Pi OS Lite

1. Download Raspberry Pi OS Lite.
2. Flash it onto the microSD card using `Raspberry Pi Imager` or `balenaEtcher`.
3. Enable SSH (create an empty file named `ssh` in the boot partition).

### 2. Boot and Connect

1. Insert the SD card into Pi Zero and boot.
2. Connect via SSH from your laptop/PC:

   ```bash
   ssh pi@<raspberry_pi_ip>
   ```

   (Default password: `raspberry`)

### 3. Update System

```bash
sudo apt update && sudo apt upgrade -y
```

### 4. Attach and Mount USB Drive

1. Plug in the USB drive.
2. Check if detected:

   ```bash
   lsblk
   ```
3. Create a mount point and mount:

   ```bash
   sudo mkdir /mnt/usbdrive
   sudo mount /dev/sda1 /mnt/usbdrive
   ```
4. (Optional) Add to `/etc/fstab` for auto-mount at boot.

### 5. Install and Configure Samba

```bash
sudo apt install samba samba-common-bin -y
```

Edit Samba config:

```bash
sudo nano /etc/samba/smb.conf
```

Add at the bottom:

```ini
[SharedUSB]
   path = /mnt/usbdrive
   browseable = yes
   writeable = yes
   only guest = no
   create mask = 0777
   directory mask = 0777
   public = yes
```

Set Samba password for user `pi`:

```bash
sudo smbpasswd -a pi
```

Restart Samba:

```bash
sudo systemctl restart smbd
```

### 6. Access the NAS

From another machine on the same network:

* On Linux:

  ```bash
  smb://<raspberry_pi_ip>/SharedUSB
  ```
* On Windows:

  ```
  \\<raspberry_pi_ip>\SharedUSB
  ```
* On macOS:

  ```
  smb://<raspberry_pi_ip>/SharedUSB
  ```

---

## Result

You now have a working **Mini NAS** where the USB drive acts as shared storage, accessible from any device on the local network.

---

## Future Improvements

* Enable external HDD/SSD support for larger storage.
* Configure user permissions for multiple users.
* Add DLNA or FTP support for media streaming.
* Explore RAID setup with multiple drives.
