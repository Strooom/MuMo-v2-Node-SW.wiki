# Output Frequency
Our node will have multiple sensors chips (we call them `sensorDevices`), and some sensors can measure multiple parameters, eg the BME680 measures temperature, relative humidity and barometric pressure. We call them `sensorChannels`. So our unit has a collection of sensorDevices, and each sensorDevice has one or more sensorChannels.

It's important to limit the number of measurements to the amount really needed:
* each measurement is recorded into memory. More measurements will fill up the available memory faster, after which the old measurements will be overwritten by new ones.
* sampling sensors and transmitting the measurements costs energy, so more measurements means shorter battery life, 

For every sensorChannel you can control how often a measurement is done. You can choose from the following:
* 0 = off : channel will not produce outputs
* 1 = every minute
* 2 = every 2 minutes
* 3 = every 5 minutes
* 4 = every 10 minutes
* 5 = every 15 minutes
* 6 = every 30 minutes
* 7 = every hour
* 8 = every 2 hours
* 9 = every 4 hours
* 10 = every 6 hours
* 11 = every 12 hours
* 12 = every 24 hours
* 13 = every 48 hours

Example : temperature may change rapidly so we measure it every 10 minutes, whereas battery voltage only needs one measurement per day.

# Oversampling
Each type of sensor may benefit from an amount of 'oversampling', ie. take multiple samples which are then **averaged** into a single measurement value. The result is often a better accuracy as well as filtering of some measurement noise. The following settings are possible:
* 0 : no oversampling, each sample is an output 
* 1 : average 2 samples to an output
* 2 : average 4 samples to an output
* 3 : average 10 samples to an output

#Setting a sensor via the CLI or Downlink
When configuring a sensor, either via the CLI or via a LoRaWAN Downlink message, you always provide the following parameters
<deviceIndex> <channelIndex> <outputFreqency 0..13> <oversampling 0..3>

Example using the CLI : `ss 2 0 0 4` : sets the BME680 (device #2), temperature (channel #0) to output no oversampling and output every 10 minutes 
Example using Downlink : using port **2**, send 02 00 00 04

Note : when configuring sensors via the Downlink, you can combine several configurations in a single message, to speed up configuring the whole device.
Note : when sending a downlink via 'Messaging' in 'The Things Network' console, it expects hexadecimal bytes. So to send (eg) the value of 12 (one output every day) you need to send 02 00 00 0C