Using LoRaWAN implies limiting the networking bandwidth to the minimum, so sending only the minimum **payload** and with the minimum **frequency**.

Our node will have multiple sensors chips (we call them `sensorDevices`), and some sensors can measure multiple parameters, eg the BME680 measures temperature, relative humidity and barometric pressure. We call them `sensorChannels`.ice 

So our unit has a collection of sensorDevices, and each sensorDevice has one or more sensorChannels.
For each sensorChannel, we can set a number of parameters to control :
* how often measurements are taken : prescaling, oversampling, for low power and high power
* what happens with the measurement : send to logging, store in EEPROM, transmit via network, show on display


# Oversampling

Each type of sensor may benefit from an amount of 'oversampling', ie. take multiple samples which are then **averaged **into a single measurement value. The result is often a better accuracy as well as filtering of some measurement noise. If oversampling is set to 0, there is no averaging.

Value is 0-31, representing an oversampling of 1 to 32 samples per calculated measurement

# Prescaler

Further, not all measurements change with the same frequency. Eg. temperature may rise quite quickly, eg 1 degreee / minute, but barometric pressure, battery-level etc are changing much slower. So they can be sampled and transmitted less frequently. If prescaler is set to 0, sampling occurs at the maximum rate.

Value is 0-65535, representing a prescaler from 1 (no prescaling) to 65536 (taking a sample each 65536 ticks of the root sampling rate)
