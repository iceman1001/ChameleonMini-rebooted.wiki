# Welcome to the <img src='http://up.picr.de/31266522iw.jpg' border='0' alt='Bild'/>Mini-rebooted wiki!
<img src='http://up.picr.de/31266546xo.jpg' border='0' alt='Bild'/>

***

## How to set up a development environment?

Install your favorite development environment:

e.g. Eclipse (Oxygen)

`sudo apt install eclipse eclipse-cdt`

Start Eclipse and go to the Eclipse Marketplace
→ Help → Eclipse Marketplace

Search for AVR Eclipse Plugin and install it.

## Setting up your Project with the AVR Plugin

Project→Properties
AVR tab on the left? - so you can change the target hardware to atxmega32a4u and rebuild the index.

If not so, you can change the target hardware within C/C++ Build → Environment.

Here change the value of AVRTARGETMCU to atxmega32a4u. 

C/C++ Build → Tool Chain Editor: AVR-GCC Toolchain

Maybe you need to check out C/C++ General → Paths and Symbols too:

__ _AVR_DEVICE_NAME_ __ = atxmega32a4u

After all changes rebuild the index.

***

## How to compile the firmware?

### OS: Linux

Debian, Ubuntu, ...


**Requirements:** 

* avr-libc 
* binutils-avr 
* gcc-avr 
* avrdude 
* libusb-dev


**Install packages:**

`sudo apt-get install avr-libc binutils-avr gcc-avr avrdude libusb-dev`

Go to your firmware folder where the makefile is located and run `make`.



### OS: Windows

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


### OS: Mac OSX

**Requirements:**
* xcode
* homebrew
* avr-gcc


**Install packages:**

`xcode-select --install`

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

`brew tap osx-cross/avr`

`brew install avr-gcc` 

not needed yet, but maybe in the future, for creating the bootloader:
`brew install srecord`