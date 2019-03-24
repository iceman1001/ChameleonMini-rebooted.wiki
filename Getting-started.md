# Getting started (Windows beginners walkthrough)

Some directions for **Chameleon Mini RevE Rebooted** beginners, so that they can quickly start to use it.

**Do Windows before anything else if your goal is to get RevE working fast**. It is the easiest way. On Linux and OSX, the GUI might not work depending on the firmware version you have, flashing may be a pain, and tempted to build firmwares or play with serial terminal, you might burn too much time on some traditional compilation and environment issues. This is for **Windows 10**, but might work on 7 and 8. Working on a Windows VM is possible, it worked perfectly for me.

Your can simply test and use (A and B), or learn the basics (1 to 5) by just reading the whole page: 
 * Step 1 or A : [Plug & play start check with GUI](#plug--play-start-check-with-gui)
 * Step 2 : [Get or compile a firmware](#get-or-compile-a-firmware)
 * Step 3 : [Get ready to flash: "bootloader" mode](#get-ready-to-flash-bootloader-mode)
 * Step 4 : [Flash your firmware](#flash-your-firmware)
 * Step 5 or B : [Chameleon Mini RevE Rebooted Usage 101](#chameleon-mini-reve-rebooted-usage-101)
 * Bonus step : no more light.

## Plug & play start check with GUI

Just **check your device can be talked with** on Windows. This should be plug & play. Plug your device in USB port (USB 2 and 3 have been working for me, either within hub or directly plugged to a USB port), and fire a GUI tool up:
 * the one from this repo creator, [Chameleon Mini Rebooted GUI](https://github.com/iceman1001/ChameleonMini-rebootedGUI)
 * [this one from Lab401](https://lab401.com/products/chameleon-mini/software.zip), based on Chameleon Mini Rebooted GUI. This will be a simplest choice, as it is portable, and comes with executables that would be needed later in "Extras" folder

A red LED should be lighted on on the RevE. The output console of GUI tool should say `Success, found Chameleon Mini device on 'COMX' with Firmware RevE rebooted installed`, and the "Settings" tab of GUI should show "CONNECTED" green strap. If not, try to click "Connect", plug/unplug device, change USB cable and other basic USB devices trial & error kungfu.

From now on, you can learn how to flash a firmware in next steps, or [jump straight into usage](#chameleon-mini-reve-rebooted-usage-101).

## Get or compile a firmware

**Get existing firmware**, or build a new one from this repo sources: 
 * existing one: 
   * [original manufacturer one](https://github.com/iceman1001/ChameleonMini-rebooted/files/1573135/bootloader-files.zip) (the one probably built-in when you purchase), 
   * a [latest manufacturer compiled one](https://lab401.com/products/chameleon-mini/firmware/latest.zip) (could be newer)
 * build your one from this repo: 
   * I do not advise to compile a firmware for a quick startup. Managed to do it on a Debian-based Linux, [as described in this wiki](Flashing-Linux-(Unix)), and on OSX, with some tuning I described in issue [#89](https://github.com/iceman1001/ChameleonMini-rebooted/issues/89). I advise NOT to attempt any flashing with Linux or OSX for now, or you may have a bad time
   * If you choose to compile anyway, and succeeded to do so, just get the ".hex" and ".eep" files built by successful compilation and consider it firmware

## Get ready to flash: "bootloader" mode

The RevE need to be put in so called "bootloader" mode, where it will loose functionality, but be ready to get written on, so that we can set internal program. If you put a CR2032 battery button in your device already, well remove it (flashing with battery might be dangerous).

**Put your RevE in boot loader mode**, directly from the GUI ("Settings" tab, then "Upgrade" button). Your RevE should be connected back as a new unknown USB device, and LED should stop lighting. Close the GUI. 

If need be, you can also put in bootloader mode by unplugging USB, pressing the black button, and plugging the USB while still pressing the button.

**Setup the Atmel DFU drivers** for your "bootloader" mode plugged RevE, so that device is correctly recognized and can be flashed. To do so in Windows:
 * get the ["Drivers" files from this repo](https://github.com/iceman1001/ChameleonMini-rebooted/tree/master/Drivers). The better choice would be to get all files from this repo by choosing "Clone or Download", and then "Download ZIP", on the [main repo page](https://github.com/iceman1001/ChameleonMini-rebooted)), as other files will be needed later
 * in Windows, open "Devices manager". Open Windows start menu and type "Devices manager", or right click on computer icon in desktop, select "Properties", then "Device manager" in the left pane 
 * right click on unknown USB device within "Devices manager" devices tress, and choose "Update driver". Then points the driver setup assistant to the "Drivers" directory you downloader from this repo, and DFU driver it will be setup. You can also right-click the ".inf" file in Drivers / DFU Driver, then select "Install", but the "Devices manager" graphical way will give you immediate and visual results on driver setup success
 * you should then see your previously unknown USB device marked as Atmel USB Devices / ATxmega32A4U on the "Devices manager" devices tree

## Flash your firmware

**Setup Windows C++ Redistributable for Visual Studio 2013** (VC 12.0). These will be needed for the flasher utility to work in Windows. If you use a 64bits Windows, you ALSO have to setup the x86 ones (I had a hard time on that, the flash utility does not start if you do not have the x86 VC 12.0 redistributable on a 64bits system). Both (x64 and x86) can be downloaded [from Microsoft here](https://support.microsoft.com/en-us/help/3179560).

**Flash your firmware** with "BOOT_LOADER_EXE.exe":
 * you will find this tool in the "Extras" folder of the GUI tool I recommended in this page [first step](#plug--play-start-check-with-gui). If you do not have it (because you choose another tool), get it [from this repo](https://github.com/iceman1001/ChameleonMini-rebooted/blob/master/Software/Win32/BOOT_LOADER_EXE.exe?raw=true) (Software / Win32)
 * for an existing downloaded firmware: put the "myfile.bin" and "myfilee.bin" files (that you downloaded in ZIP files during [previous step](#get-or-compile-a-firmware) in the same folder than "BOOT_LOADER_EXE.exe" (this should be "Extras"), and double click the "BOOT_LOADER_EXE.exe". Done.
 * for a compiled firmware: get other needed tools from Software / FlashTools [in this repo](https://github.com/iceman1001/ChameleonMini-rebooted/tree/master/Software/FlashTools), and put it in the same folder than "BOOT_LOADER_EXE.exe". Put the ".hex" and ".eep" files you got from compiling in previous step in the same folder, and fire "flash.bat" up. The script will fire up "BOOT_LOADER_EXE.exe" by itself at the end

More detailed instructions on flashing, including case where you compiled your firmware can be found [on this wiki](Flashing---windows).

Close GUI, disconnect USB RevE, connect it back and fire the GUI (you got from first step) up once again. Now **you should be all set**. 

## Chameleon Mini RevE Rebooted Usage 101

For now (?) RevE **can only help getting a first key from a dialogue with a reader, randomize/set UIDs to simulate on readers, and simulate various copied cards**, on **MIFARE** setups only.

RevE can be used "stand-alone", while not plugged, if you put a CR2032 button battery in it. You have to open the device (with help of a plastic card or plectrum, but no metallic tool, to avoid damage). The battery should always be removed before any flashing operation.

RevE has 1 usage button (the black one), with a "short press", "long press", and "long press while plugging USB" usage ([bootloader](#get-ready-to-flash-bootloader-mode) mode). The red button is used to power-on the device when used stand-alone on battery. You have to keep the red button pressed to use the black one when stand-alone on battery.

Once set and plugged, a RevE is seen as a USB modem, and can be talked with using a "serial" terminal, with AT compliant commands, or with a [GUI](Tools-and-utilities), like the one you got from the [first step](#plug--play-start-check-with-gui). GUI also have a terminal functionality, in case you want to [play with commands](Terminal-Commands) instead of clicking, or use commands that are not implemented in GUI (like "READONLY"). Just note that for any linked firmware in this page, you must add "MY" at the end of each command. (i.e. commands names all end with "my"). If you compiled the firmware by yourself from this repo recently, you should not have the "my" suffix.

RevE has 8 "cards" slots you can use to simulate cards/UIDs and : 
 * each slot can be setup with its [own configuration](https://github.com/iceman1001/ChameleonMini-rebooted/wiki/Configurations) (reader sniff, card copy emulation, or UID player). You have to select the slots you want to set in the GUI by ticking the slot check, tuning settings, then clicking "Apply" (with command line
 * to simulate a card, you have to "Upload Dump" on current "active" slot, that you can choose with "Set Active"
 * RevE does not copy cards. You can copy/dump cards with another reader device like proxmark3, and cheapest SLC3711 or ACR122 readers
 * slots are numbered from 1 to 8 in GUI, but from 0 to 7 in command line
 * you can only do MIFARE 4k stuff on 1st slot. Others can do MIFARE 1k and Ultralight

The "Dump Management" GUI tab is useful to open cards dumps and change them if needed. Use a "Template" to highlight cards keys and ACL. If you open a dump here, then you won't be able to upload the same file in a slot while loaded. Save your opened dump in another file, or close and reopen GUI.

***

Based on issue [#88](https://github.com/iceman1001/ChameleonMini-rebooted/issues/88), where you may find more beginners directions.