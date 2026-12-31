# WSL 2 (Windows 11) Ubuntu Setup
This document describes how to configure a WSL 2 environment to use BOOTSEL mode on a Raspberry Pi Pico.

## Prerequisites
- Windows 11 is installed
- WSL 2 is enabled
- Ubuntu is running on WSL 2

## Problem
In a WSL 2 environment, USB devices are not recognized directly. Therefore, even if you connect a Raspberry Pi Pico in BOOTSEL mode, it is not visible from WSL. This prevents you from writing firmware to or debugging the Pico. Although you can mount it manually, the procedure is cumbersome each time.

This guide uses usbipd to make the USB device visible from WSL. usbipd is a tool that shares USB devices from Windows and makes them accessible from WSL.

## Installing and Configuring usbipd on Windows

First, install usbipd.

```sh
winget install --interactive --exact dorssel.usbipd-win
```

Next, open PowerShell with administrator privileges, connect the Raspberry Pi Pico in BOOTSEL mode, and run the following command.

```powershell
usbipd list
```

This displays a list of connected USB devices. Confirm that the Raspberry Pi Pico is listed.

Once it appears, connect the Pico to WSL with the following commands.

```powershell
usbipd bind -b <BusID>
usbipd attach --wsl --hardware-id 2e8a:0003 --auto-attach
```

For `<BusID>`, specify the bus ID of the Pico shown in the previous list.
The hardware ID `2e8a:0003` is for the RP2040. For the RP2350, use `2e8a:000f`.

After this setup, when you insert the Pico into the USB port in BOOTSEL mode, it will be recognized by WSL.

## WSL-Side Configuration

First, create the mount-point directory.

```sh
sudo mkdir -p /run/media/${USER}/RPI-RP2 /run/media/${USER}/RP2350
sudo chown -R ${USER}:${USER} /run/media/${USER}/
```

Next, create a udev rule so that the Pico is mounted automatically when it is connected.
This rule uses double quotes instead of single quotes because `${USER}`, `id -u`, and `id -g` must be expanded when the file is written.

This does not work correctly when executed inside a script, so run it directly in the shell.

```sh
sudo tee /etc/udev/rules.d/99-rpi-rp2-automount.rules << EOF
ACTION=="add", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RPI-RP2", RUN+="/usr/bin/systemd-mount --no-block --automount=no -o uid=$(id -u),gid=$(id -g),flush /dev/%k /run/media/${USER}/RPI-RP2"
ACTION=="remove", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RPI-RP2", RUN+="/usr/bin/systemd-mount --umount /run/media/${USER}/RPI-RP2"
ACTION=="add", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RP2350", RUN+="/usr/bin/systemd-mount --no-block --automount=no -o uid=$(id -u),gid=$(id -g),flush /dev/%k /run/media/${USER}/RP2350"
ACTION=="remove", SUBSYSTEM=="block", ENV{ID_FS_LABEL}=="RP2350", RUN+="/usr/bin/systemd-mount --umount /run/media/${USER}/RP2350"
EOF
sudo udevadm control --reload-rules
```

After this setup, when you connect the Raspberry Pi Pico in BOOTSEL mode, it is automatically mounted at `/run/media/${USER}/RPI-RP2` (RP2040) or `/run/media/${USER}/RP2350` (RP2350).
