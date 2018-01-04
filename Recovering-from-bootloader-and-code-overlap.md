## The problem
```
C:\Chameleon RevE Rebooted Software\FlashTools>flash.bat
... (compressed for readability)
Creating the EEPROM binary...
Write done!
Creating the Flash binary...
Write done!

Flashing the files onto the "Chameleon-Mini Rev-E Rebooted"...
old_driver_bootloader
Erasing flash...  Success
Checking memory from 0x0 to 0x6FFF...  Empty.
0%                            100%  Programming 0x40 bytes...
[>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>]  Success
0%                            100%  Reading 0x400 bytes...
Bootloader and code overlap.
Use --suppress-bootloader-mem to ignore
```
Congrats, you managed to [fit a square peg into a round hole](https://i.imgur.com/O8jrsa0.jpg).

## The solution
While stock flasher utility won't help you, your lord and savior [@iceman1001](https://github.com/iceman1001) faced the same problem ([#16](https://github.com/iceman1001/ChameleonMini-rebooted/issues/16#issuecomment-355342079)) and was able to fix it with Atmel Studio 7. You'll have to build the project with the software made by Microchip (Here be dragons) and then flash the device with the AVRISP mkII interface. It worked using these settings:

![](https://camo.githubusercontent.com/630c4ac0a3028e9629ddfbe84b0faf49d1060e70/687474703a2f2f7777772e6963656465762e73652f6368616d656c656f6e5f6d696e695f726576452f61746d656c5f66757365732e706e67)

[Archived [here](https://i.imgur.com/aGeKocb.png), just in case]

### Settings explaination
The fuses should be set this way due to the fact the Chinese version lacks the power switch present in the original chameleon. Using these settings, battery power is automatically detected while, if not used, the device wouldn't start due to too low voltage (< 2.2V) or the flash wouldn't be stable.