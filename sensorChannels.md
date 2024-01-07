Using LoRaWAN implies limiting the networking bandwidth to the minimum, so sending only the minimum **payload** and with the minimum **frequency**.

Our node will have multiple sensors chips (we call them `sensorDevices`), and some sensors can measure multiple parameters, eg the BME680 measures temperature, relative humidity and barometric pressure. We call them `sensorChannels`.ice 

So our unit has a collection of sensorDevices, and each sensorDevice has one or more sensorChannels.
As all sensorChannels represent different physical properties, they have different needs in terms of how frequently they are sampled. 
Eg. temperature may change rapidly so we measure it every 10 minutes, whereas battery voltage only needs one measurement per day.

Additionally, doing measurements consumes energy, so we need to optimize that as well. So it will be possible to define different settings for when the device is running on battery versus when it is on USB power. Example : while running on battery, we measure the battery voltage once per day. (typical battery lifetime is a year). But when we are on USB power we may measure it every 10 minutes, to have a closer follow up of the battery charging process.

For each sensorChannel, we can set a number of parameters to control :
* how often measurements are taken : prescaling, oversampling, for low power and high power
* what happens with the measurement : send to logging, store in EEPROM, transmit via network, show on display


# Oversampling

Each type of sensor may benefit from an amount of 'oversampling', ie. take multiple samples which are then **averaged **into a single measurement value. The result is often a better accuracy as well as filtering of some measurement noise. If oversampling is set to 0, there is no averaging.

Value is 0-15, representing an oversampling of 1 to 16 samples per calculated measurement

# Prescaler

Further, not all measurements change with the same frequency. Eg. temperature may rise quite quickly, eg 1 degreee / minute, but barometric pressure, battery-level etc are changing much slower. So they can be sampled and transmitted less frequently. 

Values are in the range [0..4095] :
0 : the sensorChannel is inactive.
1 : a sample is taken every tick, so resulting in no prescaling
n : a sample is taken every n ticks
