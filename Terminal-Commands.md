# ChameleonMini RevE Rebooted Serial Interface

If the ChameleonMini is connected via USB it can be set up and controlled with a simple terminal or TeraTerm. Alternately, see [Tools-and-utilities](https://github.com/iceman1001/ChameleonMini-rebooted/wiki/Tools-and-utilities) for other GUI-based methods of communicating with the device over serial USB. The [rebootedGUI](https://github.com/iceman1001/ChameleonMini-rebootedGUI) offers an embedded terminal that allows the same interaction.

For easier use of the command-line using a terminal software the local-echo functionality should be activated, to be able to see what is typed into the chameleon. When using TeraTerm, this can be achieved by selecting Setup -> Terminal and check "Local Echo".

<a id="top"></a>
## Command Set

The current firmware supports the following commands:

* **[VERSION](#version)**
* **[CONFIG](#config)**
* **[UID](#uid)**
* **[ATQA](#atqa)**
* **[SAK](#sak)**
* **[READONLY](#readonly)**
* **[UPLOAD](#upload)**
* **[DOWNLOAD](#download)**
* **[RESET](#reset)**
* **[UPGRADE](#upgrade)**
* **[MEMSIZE](#memsize)**
* **[UIDSIZE](#uidsize)**
* **[UIDMODE](#uidmode)**
* **[BUTTON](#button)**
* **[SETTING](#setting)**
* **[CLEAR](#clear)**
* **[CLEARALL](#clearall)**
* **[HELP](#help)**
* **[RSSI](#rssi)**
* **[DETECTION](#detection)**
* **[MEMORYINFO](#memoryinfo)**

NOTE: _Original (`Chameleon-new-1.0`) and/or older firmwares commands all end with `MY`suffix. If these doesn't work, try adding `MY` at the end of them all._

### Command return codes

Subsequent to any command sent, the Chameleon responds with a status number and a corresponding status message, separated by a colon and terminated with a carriage return and line feed (CR+LF, 0D+0A hexadecimal). Status numbers are of a three-digit decimal format with the first digit showing the severity of the answer. Status numbers beginning with a '1' denote an informational item and those beginning with a '2' denote an error.
<table>
<tr>
<th>Response </th><th>Description  </th></tr>
<tr>
<td><code>100:OK</code> </td><td>The command has been successfully executed </td></tr>
<tr>
<td><code>101:OK WITH TEXT</code> </td><td>The command has been successfully executed and this response is appended with an additional line of information, terminated with CR+LF </td></tr>
<tr>
<td><code>110:WAITING FOR XMODEM</code> </td><td>The Chameleon is waiting for an XMODEM connection to be established </td></tr>
<tr>
<td><code>120:FALSE</code> </td><td>The request is answered with false </td></tr>
<tr>
<td><code>121:TRUE</code> </td><td>The request is answered with true </td></tr>
<tr>
<td><code>200:UNKNOWN COMMAND</code> </td><td>This command is unknown to the Chameleon </td></tr>
<tr>
<td><code>201:INVALID COMMAND USAGE</code> </td><td>This action is not supported by this command </td></tr>
<tr>
<td><code>202:INVALID PARAMETER</code> </td><td>The format or value of the given parameter value is invalid </td></tr>
<tr>
<td><code>203:TIMEOUT</code> </td><td>The timeout of the currently active command has expired </td></tr>
</table>

<hr/>

VERSION<a id="version"></a>
----
^[Top](#top)

Requests version information of the current firmware.

**Syntax:** `version?`<br/>
*101:OK WITH TEXT<br/>
ChameleonMini-new-1.0*

CONFIG<a id="config"></a>
----
^[Top](#top)

Get/Set the configuration of the current slot.<br>
*Note: The ChameleonMini has 8 possible slots (1-8)*

Returns a list of the available configurations (see Configurations)<br/>
**Syntax:** `config`<br>
*101:OK WITH TEXT<br/>
NONE,MF\_ULTRALIGHT,MF\_CLASSIC\_1K,MF\_CLASSIC\_4K*

Set the configuration of the current slot as a MIFARE classic 4K emulation.<br>
**Syntax:** `config=MF_CLASSIC_4K`<br>
*101:OK WITH TEXT<br>*

Returns the configuration of the current slot.<br>
**Syntax:** `config?`<br>
*101:OK WITH TEXT<br>
MF\_CLASSIC\_4K<br>*

UID<a id="uid"></a>
----
^[Top](#top)

Returns the UID of a card in the current slot.<br>
**Syntax:** `uid?`<br>
*101:OK WITH TEXT<br>
9E63BC03A<br>*

Sets a new UID, passed in hexadecimal notation.<br/>
**Syntax:** `uid=9E63BC03A`<br>
*101:OK WITH TEXT*<br>

ATQA<a id="atqa"></a>
----
^[Top](#top)

Returns the ATQA of a card in the current slot.<br>
**Syntax:** `atqa?`<br>
*101:OK WITH TEXT<br>
0044<br>*

Sets a new ATQA, passed in hexadecimal notation. Must be four (4) digits.<br/>
**Syntax:** `atqa=0004`<br>
*100:OK*<br>

SAK<a id="sak"></a>
----
^[Top](#top)

Returns the SAK of a card in the current slot.<br>
**Syntax:** `sak?`<br>
*101:OK WITH TEXT<br>
04<br>*

Sets a new SAK, passed in hexadecimal notation. Must be two (2) digits.<br/>
**Syntax:** `sak=04`<br>
*100:OK*<br>

READONLY<a id="readonly"></a>
----
^[Top](#top)

Configures the read-only mode to the internal memory. Activates (1) or deactivates (0) the read-only mode (***Any writing to the memory is silently ignored.***)<br>

Print the possible states.<br>
**Syntax:** `readonly`<br>
*101:OK WITH TEXT<br>
1,0<br>*

Returns the current state of the read-only mode.<br>
**Syntax:** `readonly?`<br>
*101:OK WITH TEXT<br>
0<br>*

Activate the read-only mode<br>
**Syntax:** `readonly=1`<br>
*100:OK<br>*


UPLOAD<a id="upload"></a>
----
^[Top](#top)

Waits for an XModem connection in order to upload a new virtualized card into the currently selected slot, with a size up to the current memory size.

**Syntax:** `upload`\<ENTER\><br>
**See also:** This listing of [stock tag/card dumps](https://github.com/emsec/ChameleonMini/tree/master/Dumps) which can be used with this command and the device.<br/>


DOWNLOAD<a id="download"></a>
----
^[Top](#top)

Waits for an XModem connection in order to download a virtualized card with the current memory size.

**Syntax:** `download`\<ENTER\><br>


RESET<a id="reset"></a>
----
^[Top](#top)

Reboots the Chameleon, i.e., power down and subsequent power-up. Note: A reset usually requires a new Terminal session.

**Syntax:** `reset`\<ENTER\><br>


UPGRADE<a id="upgrade"></a>
----
^[Top](#top)

Sets the Chameleon into firmware upgrade mode (DFU). This command can be used instead of holding the BUTTON while power-on to trigger the bootloader.

**Syntax:** `upgrade`\<ENTER\><br>


MEMSIZE<a id="memsize"></a>
----
^[Top](#top)

Returns the memory size occupied by the current configuration in Byte.

**Syntax:** `memsize?`<br>
*101:OK WITH TEXT<br>
4096<br>*


UIDSIZE<a id="uidsize"></a>
----
^[Top](#top)

Returns the UID size of the currently selected card type in Byte.<br>

**Syntax:** `uidsize?`<br>
*101:OK WITH TEXT<br>
4<br>*


UIDMODE<a id="uidmode"></a>
----
^[Top](#top)

Returns 1 if auth like a magic card, 0 as normal. effective to type Mifare classic and Ntag21x.<br>

**Syntax:** `uidmode?`<br>
UIDMODE=0<br>
*101:OK WITH TEXT<br>

Sets the PWD command act mode.<br>
**Syntax:** `uidmode=1`<br>
*101:OK WITH TEXT<br>

For Ntag21x card, there is a PWD command for auth the read access, and it will compare the password saved in<br>
specified page(2Bh/85h/E5h for 213/215/216), which returned PACK(2Ch/86h/E6h) for success.For magic mode, return<br>
the PACK bytes directly bypass.


BUTTON<a id="button"></a>
----
^[Top](#top)

Get/Set the action for pressing the button shortly.<br>

Returns a list of the available button actions.<br>
**Syntax:** `button`<br>
*101:OK WITH TEXT<br>
NONE,RANDOM_UID,UID\_LEFT\_INCREMENT,UID\_RIGHT\_INCREMENT,UID\_LEFT\_DECREMENT,UID\_RIGHT\_DECREMENT,SWITCHCARD*

Returns the currently set action for pressing the right button shortly. DEFAULT: SWITCHCARD.<br>
**Syntax:** `button?`<br>
*101:OK WITH TEXT<br>
SWITCHCARD<br>*

Sets the action for pressing the button shortly.<br>
**Syntax:** `button=random_uid`


SETTING<a id="setting"></a>
----
^[Top](#top)

Get/Set the active slot (number between 1 and 8) for the card/reader emulation (see Settings).

Returns the currently activated slot.<br>
**Syntax:** `setting?`<br>
*101:OK WITH TEXT<br>
NO.1*

Sets the active slot to 2<br>
**Syntax:** `setting=2`<br>
*100:OK*


CLEAR<a id="clear"></a>
----
^[Top](#top)

Clears the content of the current slot and reset its configuration to default.<br/>

**Syntax:** `clear`\<ENTER\><br>
*100:OK<br>*


CLEARALL<a id="clearall"></a>
----
^[Top](#top)

Clears the content of all slots and memories (SPI Flash, EEPROM) at once, and reset slots to their default configuration.<br/>

**Syntax:** `clearall`\<ENTER\><br>
*100:OK<br>*


HELP<a id="help"></a>
----
^[Top](#top)

Returns a comma-separated list of all commands supported by the current firmware.

**Syntax:** `help`<br>
*101:OK WITH TEXT<br>
VERSION,CONFIG,UID,READONLY,UPL....*


RSSI<a id="rssi"></a>
----
^[Top](#top)

Returns the voltage measured at the antenna of the Chameleon, e.g., to detect the presence of an RF field or compare the field strength of different RFID readers.

**Syntax:** `rssi?`\<ENTER\><br>
*101:OK WITH TEXT<br>
2648 mV*

DETECTION<a id="detection"></a>
----
^[Top](#top)

Performs the MF Classic Key attack to a reader.

**Syntax:** `detection?`\<ENTER\><br>
*100:OK<br>*

MEMORYINFO<a id="memoryinfo"></a>
----
^[Top](#top)

Returns information about the embedded memory (SPI Flash and EEPROM), and available byte size per slot/setting, for debug purposes.<br />
This command is not available by default. The `#SETTINGS    += -DCONFIG_DEBUG_MEMORYINFO_COMMAND` line must be uncommented in `Makefile` for it to be.

**Syntax:** `memoryinfo`\<ENTER\><br />
```
101:OK WITH TEXT<br/>
SPI Flash:<br/>
- Bytes Per Setting: 131072<br/>
- MDID Bytes: 1F250000<br/>
- Memory size: 8 Mbits (1024 KBytes)<br/>
EEPROM:<br/>
- Bytes Per Setting: 128<br/>
- Memory size: 1024 Bytes<br/>
```


<br/><br/>
*Props to @AndreasBujok for the layout*