# Intro
The firmware of the device can be updated in two ways:
* via the SWD debug port, using an ST-Link interface.
* via the USB port.

**Note** : the mini datalogger has no USB port, it only allows firmware updates via the SWD port.

# Update Software
In order to update the firmware, on your PC, you will need the STM32CubeProgrammer application. It can be obtained for free from [ST-MicroElectronics](https://www.st.com/en/development-tools/stm32cubeprog.html)

# Obtaining the new firmware
The datalogger firmware can be easily found on [github](https://github.com/Strooom/MuMo-v2-Node-SW/releases). You need the **.elf** file.

# Update via USB
Step-by-step procedure for upgrading the firmware via USB :
1. connect the datalogger to your PC with a USB cable. This will create a serial port, note the number of this port (COMxx)
2. while powered via USB, reset the datalogger with a paperclip. This puts the datalogger in 'bootloader' mode
3. open STM32CubeProgrammer, and at the top-right, select **UART** and the correct COM port, then '**Connect**'. The log should show proper connection.
4. on the left, select the 'programming' icon (second from top), and browse to the .elf file
5. click '**Start Programming**'- follow the green progress-bar until programming is completed
6. at top right, '**Disconnect**' the datalogger
7. remove USB cable from datalogger.
8. with **no** USB cable present, reset datalogger with a paperclip. It will restart in normal operation mode.

**Note** : after reset, when the datalogger detects USB power, it boots in bootloader mode. With no USB power present, it boots in normal mode.

**Tip** : in STM32CubeProgrammer, you can scan for UART ports. After connecting the datalogger, scan again, the port with is added is the one from the datalogger.