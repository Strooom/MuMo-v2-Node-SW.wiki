The MuMo datalogger can be configured through a command line interface from your PC:
* connect a USB cable between the device and the PC
* open a serial terminal program
* select the serial port with 'Silicon Labs' in it's name
* open the connection with 115200 bps, 8bits, no parity

All commands are abbreviated to 4 or less characters.

The command may be followed by some parameters. Command and parameters are separated with a `space`

# Command Overview
## enter
show build info and license
# ?
show help
# gds
**g**et **d**evice **s**tatus : shows basic info about the device, including which sensors are available, how sensorChannels and display are configured
# gls
**g**et **l**orawan **s**tatus : shows how LoRaWAN is configured, and state of the MAC Layer
# gms
**g**et **m**easurements **s**tatus : shows overview of recorded measurements

