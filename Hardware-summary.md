# ChameleonMini RevE Rebooted Hardware Summary

The core micro controller is a 8-Bit Atmel [`ATxmega32A4U`](https://www.microchip.com/wwwproducts/en/ATxmega32A4U), while the SPI flash memory seems to be Adesto [`AT45DB0x1D`](Reference-SPI-Memory) family.

You can find schematics of ChameleonMini RevE Rebooted wiring in this repo, at `/Schematics` folder.

|Item|Description|
|---|---|
|Internal Flash (Code memory for program)|32 Kb|
|External SPI Flash (Persistent external storage memory)|512 or 1024 Kb, depending on cases (see [here](Reference-SPI-Memory))|
|Bootloader section|4 Kb (at the end of Flash)|
|EEPROM (Persistent internal storage memory)|1 Kb|
|SRAM|4 Kb|
|CPU Speed|32 MIPS|

