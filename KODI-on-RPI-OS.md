# What is Kodi?
Kodi spawned from the love of media. It is an entertainment hub that brings all your digital media together into a beautiful and user friendly package. It is 100% free and open source, very customisable and runs on a wide variety of devices. It is supported by a dedicated team of volunteers and a huge community.

Kodi can be installed on every platform: Windows, IOS, Android, Linux, ... also on any hardware like as Raspberry PI.

There are different ways to install Kodi on a Raspberry PI. An easy way would be to use a Kodi centric distribution like LibreElec or Osmc. But those distributions can have some limits and you might not be able to access other functionalities than Kodi.

A more advanced way would be to install it manually on a more classic distribution. Like Raspberry PI OS.

For more information: https://kodi.wiki/view/HOW-TO:Install_Kodi_on_Raspberry_Pi

# Install KODI on Raspberry PI OS
Simply use command line:
```
sudo apt-get install kodi
```

## Autostart on Kodi
You might want Raspberry Pi OS to automatically launch Kodi at startup.

### Option 1 (.config/autostart/kodi.desktop) RECOMMENDED

Create or edit file:
```
vim .config/autostart/kodi.desktop
```

```
[Desktop Entry]
Version=1.0
Name=Kodi
GenericName=Media Center
Comment=Manage and view your media
Exec=kodi
Icon=kodi
Terminal=false
Type=Application
Categories=AudioVideo;Video;Player;TV;

Actions=Fullscreen;Standalone;

[Desktop Action Fullscreen]
Name=Open in fullscreen
Exec=kodi -fs

[Desktop Action Standalone]
Name=Open in standalone mode
Exec=kodi --standalone
```

It launches Kodi on startup, and you can exit Kodi to work on the desktop (no kodi auto-restart).

### Option 2 (without desktop)
If you want to auto-start Kodi automatically at boot, go to rc-gui on Raspbian desktop or raspi-config on a virtual terminal, and choose the option to boot to CLI/console.
Then copy/paste the following to a virtual terminal to create a systemd service for auto start:

Create file:
```
sudo vim /lib/systemd/system/kodi.service
```

Add content:
```
[Unit]
Description = Kodi Media Center
After = remote-fs.target network-online.target
Wants = network-online.target

[Service]
User = pi
Group = pi
Type = simple
ExecStart = /usr/bin/kodi-standalone
Restart = on-abort
RestartSec = 5

[Install]
WantedBy = multi-user.target
```

NOTE: 

`Restart=` configures whether the service shall be restarted when the service process exits, is killed, or a timeout is reached. Takes one of the following values: `no`, `on-success`, `on-failure`, `on-abnormal`, `on-watchdog`, `on-abort` or `always`. If set to no (the default).

`RestartSec=` configures the time to sleep before restarting a service (as configured with Restart=). Takes a unit-less value in seconds.

These two options have to be under the [Service] tag in a service file.

Then enable the service:
```
sudo systemctl enable kodi.service
```
Then reboot. If you want to auto start Kodi at boot with a different user change the “User” and “Group” fields above accordingly.
In this case If you are unable to mount/access disks and also have the options to reboot and shutdown missing, check this:
https://www.raspberrypi.org/forums/view … 0#p1240007

### Option 3 (with desktop)
If you want autostart Kodi at boot but also keep the Desktop Environment on the background, just edit the file (with sudo):
```
sudo vim /etc/xdg/lxsession/LXDE-pi/autostart
```

Then add a line, preferably at the beginning of the file with:
```
@kodi
```
or 
```
@kodi-standalone
```

### Option 4 (Crontab)
This option is a bit more resource intensive because the DE is loaded on the background.
There are several ways, the simplest is to use ``crontab``:
```
crontab -e
```
Cron will ask you to choose a text editor from available options. I choose ```vim``` (maybe you need to install `vim` first).
In the new Crontab, enter the following text. 
```
@reboot kodi-standalone
```
You could also consider using Crontab to run a script.

# BOOT config /boot/firmware/config.txt
It is possible to do some hardware config at boot.

You can edit `/boot/firmware/config.txt`:

```
sudo mousepad /boot/firmware/config.txt
```

## Disbale HDMI CEC completely
add `hdmi_ignore_cec_init=1`

# Configure KODI

## Useful add-ons
* ``opensubtitles.org`` (you will need to create a account)
* ``Universal Movie Scrapper`` (Movie information provider)
* ``osmc skin`` (lightweight, minimalist and clean skin for Kodi, with backup feature): https://github.com/osmc/skin.osmc/releases
* ``keymaps`` (to edit keymap of your controller)
* `backups` (to backup kodi config, data, etc...)

## Tips
* Kodi crashes at exit: https://www.drivereasy.com/knowledge/kodi-keeps-crashing-fixed/

# Issues
## Kodi keep buffering when reading from local
Create file `/home/pi/.kodi/userdata/advancedsettings.xml` and add:
```
<advancedsettings>
  <cache>
    <buffermode>1</buffermode>
    <memorysize>157286400</memorysize>
    <readfactor>1.5</readfactor>
  </cache>
</advancedsettings>
```
This tells Kodi to buffer content from all sources and filesystems, tells it to use ~150MB of memory for the cache (which requires a total of ~450MB of free RAM at any given time to work correctly), and sets its read rate for 1.5 times the playback rate (so if your media is ~10Mbps, it reads ahead 15Mbps, so your cache is always more full than you strictly require at any given time).

Also it requires you to add local samba drive using NFS (and not SMB).