# Intro
Some of the configuration of the datalogger can be done via LoRaWAN. This has the advantage that you do not need physical access to the device. Of course it requires a working LoRaWAN radio-connection. Furthermore, keep in mind that our devices work in LoRaWAN class A, which means that information can only be sent to the device (downlink) after the device itself sends something to the network (uplink). Depending on your configuration, this may take several minutes or hours.

# Downlink Commands
## set display
With this command you can configure the contents on the display. See [Display](https://github.com/Strooom/MuMo-v2-Node-SW/wiki/Display) and the [set Display](https://github.com/Strooom/MuMo-v2-Node-SW/wiki/Command-Line-Interface-%E2%80%90-CLI#sd) CLI command.

Send a downlink with `port 1` and `<displayLineIndex 0...2><sensorDeviceIndex><sensorChannelIndex>` as data (3 bytes per display line). You can configure multiple lines of the display in 1 downlink message. Example
`00 02 00 01 02 01 02 03 00` sets top line to BME680-temperature, middle line to BME680-humidity and bottom line to TSL2591-lux.

## set sensor
With this command you can configure a sensorChannel, similar to configuration via the [CLI](https://github.com/Strooom/MuMo-v2-Node-SW/wiki/Command-Line-Interface-%E2%80%90-CLI#ss).

Send a downlink with `port 2` and `<sensorDeviceIndex><sensorChannelIndex><oversampling 0..3><outputFrequency 0..13>` as data (4 bytes per sensorChannel). You can configure multiple sensorChannels in 1 downlink message. Example 
`02 00 00 04 02 00 00 04` sets BME680-temperature and BME-humidity, both to no oversampling and output every 10 minutes.

**Note** : when sending a downlink via 'Messaging' in 'The Things Network' console, it expects **hexadecimal** bytes. So to send (eg) the value of 12 (one output every day) you need to send 02 00 00 **0C**