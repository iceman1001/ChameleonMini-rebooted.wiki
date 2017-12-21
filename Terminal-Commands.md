# Chameleon Serial Interface

If the Chameleon is connected via USB it can be set up and controlled with a simple terminal or TeraTerm.

For easier use of the command-line using a terminal software the local-echo functionality should be activated, to be able to see what is typed into the chameleon. When using TeraTerm, this can be achieved by selecting Setup -> Terminal and check "Local Echo".

## Chameleon Command Set

The current firmware supports the following commands:

* **VERSIONMY?**: Requests version information of the current firmware.
* **CONFIGMY**: Returns a list of the available configurations.
* **CONFIGMY?**: Returns the configuration of the current slot.
* **CONFIGMY=&lt;NAME&gt;**: Sets the configuration of the current slot to &lt;NAME&gt; (See Configurations).
* **UIDMY?**: Returns the UID of a card in the current slot.
* **UIDMY=&lt;UID&gt;**: Sets a new UID, passed in hexadecimal notation.
* **READONLYMY?**: Returns the current state of the read-only mode.
* **READONLYMY=[0;1]**: Activates (1) or deactivates (0) the read-only mode (Any writing to the memory is silently ignored).
* **UPLOADMY**: Waits for an XModem connection in order to upload a new virtualized card into the currently selected slot, with a size up to the current memory size.
* **DOWNLOADMY**: Waits for an XModem connection in order to download a virtualized card with the current memory size.
* **RESETMY**: Reboots the Chameleon, i.e., power down and subsequent power-up. Note: A reset usually requires a new Terminal session.
* **UPGRADEMY**: Sets the Chameleon into firmware upgrade mode (DFU). This command can be used instead of holding the RBUTTON while power-on to trigger the bootloader.
* **MEMSIZEMY?**: Returns the memory size occupied by the current configuration in Byte.
* **UIDSIZEMY?**: Returns the UID size of the currently selected card type in Byte.
* **BUTTONMY**: Returns a list of the available button actions.
* **BUTTONMY?**: Returns the currently set action for pressing the right button shortly. DEFAULT: SWITCHCARD.
* **BUTTONMY=&lt;NAME&gt;**: Sets the action for pressing the right button shortly.
* **SETTINGMY?**: Returns the currently activated slot.
* **SETTINGMY=&lt;NUMBER&gt;**: Sets the active slot, where &lt;NUMBER&gt; is a number between 1 and 8 (see Settings).
* **CLEARMY**: Clears the content of the current slot.
* **HELPMY**: Returns a comma-separated list of all commands supported by the current firmware.
* **RSSIMY?**: Returns the voltage measured at the antenna of the Chameleon, e.g., to detect the presence of an RF field or compare the field strength of different RFID readers.
* **DETECTIONMY**:

