This guide is intended to solve further issues with Adafruit Sense Board, connected to Windows with WSL.
Tested in Windows 11 25H2 26200.8246 with WSL Ubuntu 24.04 with usbipd is installed.
For the setup of Ubuntu in WSL & usbipd, please refer to https://guide.riot-os.org/getting-started/install-wsl/
### Making the windows' drives mountpoints in WSL as Read-Only
> [!NOTE]
> This step is optional. But it's always a best practice and a good idea to tell WSL to mount windows drives (C: or D:) as read-only/dismount at all, just in case. Better safe than sorry.
1. Run in WSL:
```
sudo nano /etc/wsl.conf
```
and add this text
```
[automount]
enabled = false
mountFsTab = true
```
2. Edit the /fstab/etc
```
sudo nano /etc/fstab
```
and customize following read only template
```
C: /mnt/c drvfs defaults,ro 0 0
D: /mnt/d drvfs defaults,ro 0 0
```
where
- C: is your Windows Drive Letter
- /mnt/c is the mountpoint in WSL
- **ro** means read-only. 
- Removing the lines means to not mount the drive at all

3. Restart wsl to see the changes. Do this by running this in Windows Command Prompt/ Windows PowerShell
```
wsl --shutdown
```
then
```
wsl
```

### Enabling Automount of the Adafruit from Windows to WSL
1. Connect the Adafruit board to the computer, and set the board to the **Bootloader Mode** (press the reset button 2x). You should see a removeable drive popping up in Windows.
2. On Windows,  run this PowerShell command as **adminstrator**
```
usbipd list
```
search for the device and note down that **busid** for following command. Busid example for this code is 2-1
```
$busid ="2-1"; usbipd bind --busid $busid; usbipd attach --wsl --auto-attach --busid $busid
```
> [!NOTE]
> - The command should forward the connection from Windows to WSL, as long as the terminal is open. Closing the terminal stops the usb forwarding.
> - If you change the USB Port of the adafruit, you may need to Ctrl + C and change busid to the correct one.

2. Create the file on
```
/etc/udev/rules.d/99-automount-by-label.rules
```
and add this text:
```
ACTION=="add", SUBSYSTEM=="block", ENV{ID_FS_LABEL}!="", \
  RUN+="/usr/local/bin/automount-by-label.sh add %k %E{ID_FS_LABEL}"

ACTION=="remove", SUBSYSTEM=="block", ENV{ID_FS_LABEL}!="", \
  RUN+="/usr/local/bin/automount-by-label.sh remove %k %E{ID_FS_LABEL}"
```
then create another file on:
```
/usr/local/bin/automount-by-label.sh
```
and with this text
```
#!/bin/bash
ACTION=$1
DEVNAME=$2
LABEL=$3
MOUNT_POINT="/media/$LABEL"

case "$ACTION" in
  add)
    mkdir -p "$MOUNT_POINT"
    systemd-mount --no-block --automount=yes \
    -o uid=1000,gid=1000,umask=022 \
    "/dev/$DEVNAME" "$MOUNT_POINT"
    ;;
  remove)
    systemd-mount --umount "$MOUNT_POINT" 2>/dev/null
    rmdir "$MOUNT_POINT" 2>/dev/null
    ;;
esac
```
then run this command
```
sudo chmod +x /usr/local/bin/automount-by-label.sh
sudo udevadm control --reload-rules
```

In bootloader mode, the drive should be forwarded/mounted to **/media/\[drive\]**, where in USB Serial Mode, it is still forwarded to **/dev/ttyACM0**
> [!NOTE]
> If you want to delete or change configuration just delete
> `/etc/udev/rules.d/99-automount-by-label.rules`
> and
> `/usr/local/bin/automount-by-label.sh`

### Fixing permission issues
1. Fix permission issues with /dev/ttyACM0: (wsl reboot is needed)
Ubuntu:
```
sudo usermod -aG dialout $USER
```
Arch Linux:
```
sudo usermod -a -G uucp $USER
```
2. Fix permission issues in your repository 
```
sudo chown -R $USER:$USER . 
```