Using LoRaWAN implies limiting the networking bandwidth to the minimum, so sending only the minimum **payload** and with the minimum **frequency**.

Our node will have multiple sensors chips (we call them `sensorDevices`), and some sensors can measure multiple parameters, eg the BME680 measures temperature, relative humidity and barometric pressure. We call them `sensorChannels`.ice 

So our unit has a collection of sensorDevices, and each sensorDevice has one or more sensorChannels.
For each sensorChannel, we can set a number of parameters to control how often measurements are taken, and what happens with the results.


 could have different payload and update frequency needs.
So proposed solution is to define a number of channels, one for each property to be measured :
* batteryLevel
* temperature (note that there are several sources for temperature : BME680, STM32, ePaper display) they could use different channels
* relativeHumidity
* barometricPressure
* lightIntensity
* status : not really sensor measurement, but could report internal errors (nmbr of network failures, etc)
* events : not really sensor measurement, but could report events such as : external power connected / removed, battery charging completed, ...
* ...

# Root Sampling Rate
This parameter controls the 'systick' of the sensor sampling and is the fasted rate at which all sensors could be sampled.
Value can be set from 1 to 32 resulting in a root sampling period of 1 to 32 seconds

# Oversampling

Each type of sensor may benefit from an amount of 'oversampling', ie. take multiple samples which are then **averaged **into a single measurement value. The result is often a better accuracy as well as filtering of some measurement noise. If oversampling is set to 0, there is no averaging.

Value is 0-31, representing an oversampling of 1 to 32 samples per calculated measurement

# Prescaler

Further, not all measurements change with the same frequency. Eg. temperature may rise quite quickly, eg 1 degreee / minute, but barometric pressure, battery-level etc are changing much slower. So they can be sampled and transmitted less frequently. If prescaler is set to 0, sampling occurs at the maximum rate.

Value is 0-65535, representing a prescaler from 1 (no prescaling) to 65536 (taking a sample each 65536 ticks of the root sampling rate)

For all sensor measurements, there is an overall samplingTime, which is the minimum time between two samples.
Then for each channel, we implement a prescaler. A value of n indicates that we only sample each n-th samplingTime for this sensor.

# Examples

Assume **samplingTime **= 10 seconds 

1. for **temperature **we set overSampling = 5 and prescaler = 0, then we sample temperature every 10 seconds, we average 6 samples, and we send the result once per minute.

2. for **batteryVoltage **we set oversampling = 23 and prescaler = 359, then we sample it every hour (360 * 10 seconds), we average 24 measurements, so we send the battery level once every day.