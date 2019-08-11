# Chameleon Mini RevE Rebooted wiki
<img src='http://up.picr.de/31266546xo.jpg' border='0' alt='Bild'/>

**NOTE**: Before going any further with compilation and command-line based flashing on Unix, you should start with [this walkthrough](Getting-started).

***

## How to set up a development environment?

Install your favorite development environment:

e.g. Eclipse (Oxygen)

`sudo apt install eclipse eclipse-cdt`

Start Eclipse and go to the Eclipse Marketplace
→ Help → Eclipse Marketplace

Search for AVR Eclipse Plugin and install it.

### Setting up your Project with the AVR Plugin

Project→Properties
AVR tab on the left? - so you can change the target hardware to atxmega32a4u and rebuild the index.

If not so, you can change the target hardware within C/C++ Build → Environment.

Here change the value of AVRTARGETMCU to atxmega32a4u. 

C/C++ Build → Tool Chain Editor: AVR-GCC Toolchain

Maybe you need to check out C/C++ General → Paths and Symbols too:

__ _AVR_DEVICE_NAME_ __ = atxmega32a4u

After all changes rebuild the index.

## How to compile the firmware?
### Linux

Debian, Ubuntu

**Requirements:** 

* avr-libc 
* binutils-avr 
* gcc-avr 
* avrdude 
* libusb-dev


**Install packages:**

```sh
sudo apt-get install avr-libc binutils-avr gcc-avr avrdude libusb-dev
```

**Clone the latest version to your local system:**
```sh
git clone https://github.com/iceman1001/ChameleonMini-rebooted.git
cd ChameleonMini-rebooted
cd Firmware/Chameleon-Mini
make
```

If everything compiles you will find two new files in the current directory:
- Chameleon-Mini.eep
- Chameleon-Mini.hex

You need to upload these two files using either avr-dude or dfu-programmer.
On some/most Linux systems there seems to be a problem when using USB3 ports. This can result in errors when trying to upload or not even finding the correct mcu type.
A temporary solution might be to bring these two files over to a Windows pc and upload them using the bootloader.exe program of maybe even with the AVR Flip programmer. More on this later.

### Windows

**Requirements:**

* AVR GNU Toolchain from Atmel or Atmel Studio 7
* Cygwin
* Add the bin path of Cygwin and AVR Toolchain to the PATH environment variable

**Recommended Cygwin-packages:**

* make
* gcc-core
* gcc-g++
* util-linux
* binutils
* rsync
* python
* python3
* bash-completition
* vim
* vim-common
* diffutils
* openssh

If the setup is done --> start Cygwin and navigate to the firmware folder where the makefile is located and run `make`.

### Mac OSX

**Requirements:**
* xcode
* homebrew
* avr-gcc
* avr-binutils

**Install packages:**

```sh
xcode-select --install
brew tap osx-cross/avr
brew install avr-gcc avr-binutils avrdude
```

Not needed yet, but maybe in the future, for creating the bootloader:
```sh
brew install srecord
```

**Compile:**
Just run ```make```  in the firmware folder, `Firmware/Chameleon-Mini/`