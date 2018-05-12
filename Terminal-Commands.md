# Chameleon Serial Interface

If the Chameleon is connected via USB it can be set up and controlled with a simple terminal or TeraTerm. Alternately, see [userland applications](https://github.com/iceman1001/ChameleonMini-rebooted/wiki/Userland-applications) for other GUI-based methods of communicating with the device over serial USB.

For easier use of the command-line using a terminal software the local-echo functionality should be activated, to be able to see what is typed into the chameleon. When using TeraTerm, this can be achieved by selecting Setup -> Terminal and check "Local Echo".

<a id="top"></a>
## Chameleon Command Set

The current firmware supports the following commands:

* **[VERSIONMY](#version)**
* **[CONFIGMY](#config)**
* **[UIDMY](#uid)**
* **[READONLYMY](#readonly)**
* **[UPLOADMY](#upload)**
* **[DOWNLOADMY](#download)**
* **[RESETMY](#reset)**
* **[UPGRADEMY](#upgrade)**
* **[MEMSIZEMY](#memsize)**
* **[UIDSIZEMY](#uidsize)**
* **[BUTTONMY](#button)**
* **[SETTINGMY](#setting)**
* **[CLEARMY](#clear)**
* **[HELPMY](#help)**
* **[RSSIMY](#rssi)**
* **[DETECTIONMY](#detection)**

<br/><br/>

VERSIONMY<a id="version"></a>
----
^[Top](#top)

Requests version information of the current firmware.

**Syntax:** `versionmy?`<br/>
*101:OK WITH TEXT<br/>
ChameleonMini-new-1.0*

CONFIGMY<a id="config"></a>
----
^[Top](#top)

Get/Set the configuration of the current slot.<br>
*Note: The ChameleonMini has 8 possible slots (1-8)*

Returns a list of the available configurations (see Configurations)<br/>
**Syntax:** `configmy`<br>
*101:OK WITH TEXT<br/>
NONE,MF\_ULTRALIGHT,MF\_CLASSIC\_1K,MF\_CLASSIC\_4K*

Set the configuration of the current slot as a MIFARE classic 4K emulation.<br>
**Syntax:** `configmy=MF_CLASSIC_4K`<br>
*101:OK WITH TEXT<br>*

Returns the configuration of the current slot.<br>
**Syntax:** `configmy?`<br>
*101:OK WITH TEXT<br>
MF\_CLASSIC\_4K<br>*

UIDMY<a id="uid"></a>
----
^[Top](#top)

Returns the UID of a card in the current slot.<br>
**Syntax:** `uidmy?`<br>
*101:OK WITH TEXT<br>
9E63BC03A<br>*

Sets a new UID, passed in hexadecimal notation.<br/>
**Syntax:** `uidmy=9E63BC03A`<br>
*101:OK WITH TEXT*<br>

READONLYMY<a id="readonly"></a>
----
^[Top](#top)

Configures the read-only mode to the internal memory. Activates (1) or deactivates (0) the read-only mode (***Any writing to the memory is silently ignored.***)<br>

Print the possible states.<br>
**Syntax:** `readonlymy`<br>
*101:OK WITH TEXT<br>
1,0<br>*

Returns the current state of the read-only mode.<br>
**Syntax:** `readonlymy?`<br>
*101:OK WITH TEXT<br>
0<br>*

Activate the read-only mode<br>
**Syntax:** `readonlymy=1`<br>
*100:OK<br>*


UPLOADMY<a id="upload"></a>
----
^[Top](#top)

Waits for an XModem connection in order to upload a new virtualized card into the currently selected slot, with a size up to the current memory size.

**Syntax:** `uploadmy`\<ENTER\><br>


DOWNLOADMY<a id="download"></a>
----
^[Top](#top)

Waits for an XModem connection in order to download a virtualized card with the current memory size.

**Syntax:** `downloadmy`\<ENTER\><br>


RESETMY<a id="reset"></a>
----
^[Top](#top)

Reboots the Chameleon, i.e., power down and subsequent power-up. Note: A reset usually requires a new Terminal session.

**Syntax:** `resetmy`\<ENTER\><br>


UPGRADEMY<a id="upgrade"></a>
----
^[Top](#top)

Sets the Chameleon into firmware upgrade mode (DFU). This command can be used instead of holding the BUTTON while power-on to trigger the bootloader.

**Syntax:** `upgrademy`\<ENTER\><br>


MEMSIZEMY<a id="memsize"></a>
----
^[Top](#top)

Returns the memory size occupied by the current configuration in Byte.

**Syntax:** `memsizemy?`<br>
*101:OK WITH TEXT<br>
4096<br>*


UIDSIZEMY<a id="uidsize"></a>
----
^[Top](#top)

Returns the UID size of the currently selected card type in Byte.<br>

**Syntax:** `uidsizemy?`<br>
*101:OK WITH TEXT<br>
4<br>*


BUTTONMY<a id="button"></a>
----
^[Top](#top)

Get/Set the action for pressing the button shortly.<br>

Returns a list of the available button actions.<br>
**Syntax:** `buttonmy`<br>
*101:OK WITH TEXT<br>
NONE,RANDOM_UID,UID\_LEFT\_INCREMENT,UID\_RIGHT\_INCREMENT,UID\_LEFT\_DECREMENT,UID\_RIGHT\_DECREMENT,SWITCHCARD*

Returns the currently set action for pressing the right button shortly. DEFAULT: SWITCHCARD.<br>
**Syntax:** `buttonmy?`<br>
*101:OK WITH TEXT<br>
SWITCHCARD<br>*

Sets the action for pressing the button shortly.<br>
**Syntax:** `buttonmy=random_uid`


SETTINGMY<a id="setting"></a>
----
^[Top](#top)

Get/Set the active slot (number between 1 and 8) for the card/reader emulation (see Settings).

Returns the currently activated slot.<br>
**Syntax:** `settingmy?`<br>
*101:OK WITH TEXT<br>
NO.1*

Sets the active slot to 2<br>
**Syntax:** `settingmy=2`<br> 
*100:OK*


CLEARMY<a id="clear"></a>
----
^[Top](#top)

Clears the content of the current slot.<br/>

**Syntax:** `clearmy`\<ENTER\><br>
*100:OK<br>*


HELPMY<a id="help"></a>
----
^[Top](#top)

Returns a comma-separated list of all commands supported by the current firmware.

**Syntax:** `helpmy`<br>
*101:OK WITH TEXT<br>
VERSIONMY,CONFIGMY,UIDMY,READONLYMY,UPL....*


RSSIMY<a id="rssi"></a>
----
^[Top](#top)

Returns the voltage measured at the antenna of the Chameleon, e.g., to detect the presence of an RF field or compare the field strength of different RFID readers.

**Syntax:** `rssimy`\<ENTER\><br>
*101:OK WITH TEXT<br>
2648 mV*


DETECTIONMY<a id="detection"></a>
----
^[Top](#top)

Performs the MF Classic Key attack to a reader.

**Syntax:** `detectionmy?`\<ENTER\><br>
*100:OK<br>*

<br/><br/>
*Props to @AndreasBujok for the layout*