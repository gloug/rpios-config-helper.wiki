You can do it either using [NOOBS](https://www.raspberrypi.org/downloads/noobs/) or Raspberry PI OS image.

For more information: https://www.raspberrypi.org/documentation/installation/installing-images/README.md

# Using Raspberry Pi Imager

Raspberry Pi have developed a graphical SD card writing tool that works on Mac OS, Ubuntu 18.04 and Windows, and is the easiest option for most users as it will download the image and install it automatically to the SD card.

* Download the latest version of [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/) and install it.
    If you want to use Raspberry Pi Imager on the Raspberry Pi itself, you can install it from a terminal using `sudo apt install rpi-imager`.
* Connect an SD card reader with the SD card inside.
* Open Raspberry Pi Imager and choose the required OS from the list presented.
* Choose the SD card you wish to write your image to.
* Review your selections and click 'WRITE' to begin writing data to the SD card.

**_Note:_** if using the Raspberry Pi Imager on Windows 10 with Controlled Folder Access enabled, you will need to explicitly allow the Raspberry Pi Imager permission to write the SD card. If this is not done, Raspberry Pi Imager will fail with a "failed to write" error.

## Boot your new OS

You can now insert the SD card into the Raspberry Pi and power it up.

For the official Raspberry Pi OS, if you need to manually log in, the default user name is `pi`, with password `raspberry`. Remember the default keyboard layout is set to UK.

# Securing your Raspberry Pi
https://www.raspberrypi.org/documentation/configuration/security.md

The security of your Raspberry Pi is important. Gaps in security leave your Raspberry Pi open to hackers who can then use it without your permission.

What level of security you need depends on how you wish to use your Raspberry Pi. For example, if you are simply using your Raspberry Pi on your home network, behind a router with a firewall, then it is already quite secure by default.

However, if you wish to expose your Raspberry Pi directly to the internet, either with a direct connection (unlikely) or by letting certain protocols through your router firewall (e.g. SSH), then you need to make some basic security changes.

Even if you are hidden behind a firewall, it is sensible to take security seriously. This documentation will describe some ways of improving the security of your Raspberry Pi. Please note, though, that it is not exhaustive.

## Change your default password

The default username and password is used for every single Raspberry Pi running Raspberry Pi OS. So, if you can get access to a Raspberry Pi, and these settings have not been changed, you have root access to that Raspberry Pi.

From the command line use:
```
passwd
```
Simply type in your new password and confirm it.

It is recommanded to keep user `pi` because some Raspbian functionnalities are still depednign on it.

## Make ``sudo`` require a password

Placing `sudo` in front of a command runs it as a superuser, and by default, that does not need a password. In general, this is not a problem. However, if your Pi is exposed to the internet and somehow becomes exploited (perhaps via a webpage exploit for example), the attacker will be able to change things that require superuser credentials, unless you have set `sudo` to require a password.

To force `sudo` to require a password, enter:
```
sudo visudo /etc/sudoers.d/010_pi-nopasswd
```
and change the `pi` entry (or whichever usernames have superuser rights) to:
```
pi ALL=(ALL) PASSWD: ALL
```
Then save the file: it will be checked for any syntax errors. If no errors were detected, the file will be saved and you will be returned to the shell prompt. If errors were detected, you will be asked 'what now?' Press the 'enter' key on your keyboard: this will bring up a list of options. You will probably want to use 'e' for '(e)dit sudoers file again,' so you can edit the file and fix the problem. **Note that choosing option 'Q' will save the file with any syntax errors still in place, which makes it impossible for any user to use the sudo command.**

# Configuring

## GPU memory
For H264 encoding/decoding (so for Kodi usage). Better setup gpu_mem to 512 (maximum).

# Update your RPI
```
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get upgrade
```

If needed:
```
sudo rpi-update
```
The last command is only important for those who have not updated their packages for a very long time. Alternatively, you can also use sudo raspi-config to perform a system update. Updating may take a little while, depending on when the last time you updated.

Afterwards, we restart.

```
sudo reboot
```

## Setting up Raspberry Pi 4 Bluetooth
In order to use the integrated Bluetooth adapter of the Raspberry Pi 4, a few tools must be installed. So open the console again and enter the following:
```
sudo apt-get install pi-bluetooth
sudo apt-get install bluetooth bluez blueman
```

The second line installs packages to control the Bluetooth module via the graphical interface. At the top left should also be a Bluetooth symbol visible after a reboot (sudo reboot).

Now you can connect the Pi with other devices (such as Bluetooth mouse, smartphones, etc.) and transfer files if necessary.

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