# Intro
The MuMo datalogger can be configured through a command line interface from your PC:
* connect a USB cable between the device and the PC
* open a serial terminal program
* select the serial port with `Silicon Labs CP210x USB to UART Bridge` in it's name
* open the connection with 115200 bps, 8bits, no parity - often these will be the standard settings.

**Tip** : to identify the correct serial port, you can also proceed as follows: with the datalogger disconnected, let the terminal application scan for serial ports. Then insert the USB (you should hear a sound when the device is recognized). Then scan for serial ports again. The datalogger is connected to the serial port that was added in the list after the second scan.

# Command Syntax
* All commands are abbreviated to 4 or less characters, eg. `sn` for set name, `gds` for get device status, etc.
* Some commands may be followed by one or more parameters. In that case, command and parameters are separated with a `space`, eg. `sn newName`

# Command Overview
## `enter`
show build info and license. Example
```https://github.com/Strooom
v2.4.0 - #5d25f97
local development build - Sun Jul 20 19:08:54 2025
Creative Commons 4.0 - BY-NC-SA
Type '?' for help
```
## `?`
show help
## `gds`
get device status : shows basic info about the device, including which sensorDevices are present, how sensorChannels and display are configured, etc. Example
```
UID     : 0080E11505474A54
name    : kmska08
display : present
EEPROM  : 2 * 64K present
battery : LiFePO4 700mAh (0)
radio   : LoRa-E5-LE-HF (0)
RTC     : Tue Jul 22 09:54:23 2025
[0] LoRa-E5-LE-HF
[1] LiFePO4 700mAh
  [0] voltage [V] : averaging 4 samples, output every 24 hours
  [1] stateOfCharge [] : averaging 1 samples, output every 24 hours
[2] BME680
  [0] temperature [~C] : averaging 1 samples, output every 1 hours
  [1] relativeHumidity [%] : averaging 1 samples, output every 1 hours
  [2] barometricPressure [hPa] : disabled
[3] TSL2591
  [0] visibleLight [lux] : averaging 4 samples, output every 1 hours
[4] SHT40 not found
display line 0 : BME680 - temperature
display line 1 : BME680 - relativeHumidity
display line 2 : TSL2591 - visibleLight
```
## `gls`
get lorawan status : shows how LoRaWAN is configured, and state of the MAC Layer. Example
```
radio enabled
DevAddr  : 260BF180
NetSKey  : 0D****************************32
AppSKey  : 7E****************************E2
FrmCntUp : 2566
FrmCntDn : 163
rx1Delay : 5
DataRate : 5
rx1DROff : 0
rx2DRIdx : 3

ActiveCh : 8
Chan[00] : 868100000 Hz, 0, 5
Chan[01] : 868300000 Hz, 0, 5
Chan[02] : 868500000 Hz, 0, 5
Chan[03] : 867100000 Hz, 0, 5
Chan[04] : 867300000 Hz, 0, 5
Chan[05] : 867500000 Hz, 0, 5
Chan[06] : 867700000 Hz, 0, 5
Chan[07] : 867900000 Hz, 0, 5
Chan[08] : 0 Hz, 0, 5
Chan[09] : 0 Hz, 0, 5
Chan[10] : 0 Hz, 0, 5
Chan[11] : 0 Hz, 0, 5
Chan[12] : 0 Hz, 0, 5
Chan[13] : 0 Hz, 0, 5
Chan[14] : 0 Hz, 0, 5
Chan[15] : 0 Hz, 0, 5
```
## `gms`
get measurements status : shows overview of recorded measurements. Example
```
11323 measurements in 2496 groups
oldoffset 0 Wed Jun 25 19:26:39 2025
newoffset 71591 Tue Jul 22 11:10:27 2025
55385 bytes available
```
**Note : **This command may take a few seconds, depending on the amount of measurements recorded in memory.

## `ss`
set sensorChannel : configures the oversampling and output frequency of a sensorChannel.

`ss <sensorDeviceIndex> <sensorChannelIndex> <oversampling 0..3> <outputFrequency 0..13>`

See the output of `gds` for sensorDeviceIndexes and sensorChannelIndexes.

See [configuring sensorChannels](https://github.com/Strooom/MuMo-v2-Node-SW/wiki/Sensors#configuring-sensorchannels) for more detail on how to configure a sensorChannel oversampling and outputFrequency

Example : `ss 2 2 1 7`

results in 

`BME680 - barometricPressure : averaging 2 samples, output every 1 hours`

## `sd`
set display : configures which sensorChannels are shown on the display

`sd <displayLineIndex 0...2> <sensorDeviceIndex> <sensorChannelIndex>`

See the output of `gds` for sensorDeviceIndexes and sensorChannelIndexes.

Example : `sd 0 2 0`

results in 

`display line 0 set to BME680 - temperature`

## `sn`
set name : sets the name of the device, shown on the display.

`sn <tobename>`

**Note** : name is limited to 8 characters, and even then it may not fit, so it's recommended to use short names.

## `gm`
get recorded measurements from internal memory. Output can be in human readable format (`gm`), or in CSV by adding an optional parameter 'csv' (`gm csv`)