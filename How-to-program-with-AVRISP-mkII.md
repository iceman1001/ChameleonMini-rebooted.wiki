See also [Recovering-from-bootloader-and-code-overlap](https://github.com/iceman1001/ChameleonMini-rebooted/wiki/Recovering-from-bootloader-and-code-overlap)

## Setup

You will need:

* A bricked or non functioning Chameleon-mini, otherwise use the regular flashing tools
* A copy a firmware *with bootloader included*, or else you will flash only the program and not the bootloader
* A AVRISP mkII or clone
* Some cables if you don't buy the [Adaptor on Rfxsecure](https://www.rfxsecure.com/product/universal-flashing-adaptor-for-proxmark3-all-chameleonmini/)

## AVRISP mkII - Chameleon Pin layout

Here is the overall pin you need to connect together. The pins are written in little characters on the back of the Chameleon-mini.

|AVR | Chameleon |
|----|-----------|
|VCC   |   VCC   |
|GND   |   GND   |
|MISO  |   DAT   |
|RST(SCK)| CLK   |

 ##  Example of wiring

Here is an example of wiring without a special adapter. Disregard the LED, which is here for convenience.

![wiring](https://user-images.githubusercontent.com/1651201/56315483-1642be80-6158-11e9-8f72-f2946d7e3695.png)


## Upload in Atmel 7

Open Atmel 7, and to `Tools`->`Device Programming`

You should have the following

![AtmelStudio](https://user-images.githubusercontent.com/1651201/56315182-59e8f880-6157-11e9-8d8f-a274308ed4e6.png)

Flash a full hex file or `ITS_A_CARD.hex` and your Chameleon will work again!
You can create a full hex file with the following:
```
srec_cat.exe RevE-atxmega32a4u_104_modified.hex -intel Chameleon-Mini.hex -intel -o Full.hex -intel
```