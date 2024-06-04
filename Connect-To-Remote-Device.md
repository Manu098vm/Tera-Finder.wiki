This feature is for reading block data from the console memory (RAM), while the game is running. This allows users to view/edit Raids and Outbreaks without the need to backup and restore save files. 

### Wi-Fi Connection (sys-botbase)
1. Download [the official sys-botbase](https://github.com/olliz0r/sys-botbase/releases) and copy the ``atmosphere`` folder to the root of your SD card. 
1. Reboot your Switch to CFW and go to the internet settings. Take a note of the IP Address of your Nintendo Switch, this should be added to the configuration when setting up the Tera Finder Connection, together with port `6000`.

### USB Connection (usb-botbase)
1. Download [USB-Botbase from Koi-3088's fork](https://github.com/Koi-3088/USB-Botbase/releases). and copy the ``atmosphere`` folder to the root of your SD card, reboot your Switch to CFW and connect your console via a USB cable to your computer.
1. Download [Zadig](http://www.unitrunker.com/zadig.html) and open it, click on ``Options`` -> ``List all devices``. Select `Nintendo Switch`, choose `libusbK`, click `Replace/Reinstall`. Your driver should now be `libusbK` instead of `WinUSB`.
1. Download and install [libusb filters](http://www.mediafire.com/file/wdx5lu4c37sm1cv/libusb-win32-devel-filter-1.2.6.0.exe/file). Open the program, click ``Install a device filter``, select your Nintendo Switch.
1. On your computer, go to ``Start`` > ``Device Manager``, scroll down until you see ``libusbK Devices``, right click your device, select ``Properties``, and make note of your USB port without the leading zeroes. This should be added to the configuration when setting up the Tera Finder Connection.

### Tera Finder Connection
1. Open the Tera Finder Launcher (or PKHeX with Tera Finder as Plugin).
2. Click on `Tools` -> `Connect to Remote Device` (if using the PKHeX Plugin it's under `Tools` -> `Tera Finder Plugin` -> `Connect to Remote Device`).
3. For Wi-Fi Connections, set your console IP Address and port 6000. For USB connections, only set the Usb Port.
4. Click `Connect` and wait.

### Notes:
* It is suggested to connect the program while the game is on the Title Screen. Any raid editings done with the game opened after the initial Title Screen will need a game reboot to be effective. Outbreaks, Game Progress Flags and 7-Star Flags editings won't take any effect if they're not done on the Title Screen.
* If editings Raid seeds or Outbreaks while on the Title Screen, be sure to have booted and saved the game at least once before in the same day. Not doing so may cause seeds re-roll once button A is pressed.
* The [Poké Portal News Importer](https://github.com/Manu098vm/Tera-Finder/wiki/Raid-Event---Pok%C3%A9-Portal-News-Importer) doesn't work with the Remote Device Connection. If you want to use that feature, please load local save files.
* The use of homebrews such as Capture Sight, Edizon, Tesla Overlay, or Cheat Codes and Game Mods may shift your console memory. If you encounter connection problems, please disable all of those.