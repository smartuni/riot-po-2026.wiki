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

### Enabling Automount of the Adafruit from Windows to WSL
1. Connect the Adafruit board to the computer, and set the board to the **Bootloader Mode** (press the reset button 2x). You should see a removeable drive popping up in Windows.
2. On Windows,  run this PowerShell command as **adminstrator**
```
usbipd list
```
search for the device and note down that **busid** for following next command:
```
$busid ="<busid>"; usbipd bind --busid $busid; usbipd attach --wsl --auto-attach --busid $busid
```
> [!NOTE]
> - The command should forward the connection from Windows to WSL, as long as the terminal is open. Closing the terminal stops the usb forwarding.
> - If you change the USB Port of the adafruit, you may need to Ctrl + C and change busid to the correct one.

2. On WSL, create automount file
```
sudo nano /etc/systemd/system/media-adafruit.automount
```
and paste this text
```
[Unit]
Description=Adafruit Feather Board

[Automount]
Where=/media/adafruit
TimeoutIdleSec=0

[Install]
WantedBy=multi-user.target
```
3. Retrieve the adafruit's **device ID** by running
```
ls /dev/disk/by-id | grep Adafruit
```
4. Run
```
sudo nano /etc/systemd/system/media-adafruit.mount
```

and paste following text. **Replace the ID there, on the line What=**
```
[Unit]
Description=Adafruit Feather Board

[Mount]
What=/dev/disk/by-id/<ID>
Where=/media/adafruit
Type=vfat
Options=defaults,nofail,uid=1000,gid=1000,umask=0022

[Install]
WantedBy=multi-user.target
```
5. Restart the system daemon and enable the automount
```
sudo systemctl daemon-reload && sudo systemctl enable media-adafruit.automount && sudo systemctl start media-adafruit.automount
```
In bootloader mode, the drive should be forwarded/mounted to **/media/adafruit**, where in USB Serial Mode, it is still forwarded to **/dev/ttyACM0**
> [!NOTE]
> If you want to delete or change configuration just run
> ```
> sudo systemctl disable media-adafruit.automount
> ```
> and delete both **.automount** and **.mount** files

### Fixing permission issues (make without sudo)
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