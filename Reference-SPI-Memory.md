# Reference for SPI Flash Memory in RevE rebooted

You can check the content of yours by using `SPI_FLASHINFO` command from terminal or GUI.

Most of what users identified, following issue [#42](https://github.com/iceman1001/ChameleonMini-rebooted/issues/42), is `Adesto DataFlash AT45DB0x1E` type:
- Reference [datasheets can be found here](http://www.adestotech.com/products/data-flash/).
- Interesting repo on programming within Atmel XMEGA for this type of SPI memory [can be found here](https://github.com/harlequin-tech/flashHQ).