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

# Configure KODI

## Useful add-ons
* ``opensubtitles.org`` (you will need to create a account)
* ``Universal Movie Scrapper`` (Movie information provider)
* ``osmc skin`` (lightweight, minimalist and clean skin for Kodi, with backup feature): https://github.com/osmc/skin.osmc/releases
* ``keymaps`` (to edit keymap of your controller)