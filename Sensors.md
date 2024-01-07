An important requirement for the software is that it should accommodate different sensors.

Furthermore, many sensor chips have multiple types of sensors inside, eg. a temperature sensor and a relative humidity sensor combined in one package. It even gets more complicated as eg the temperature is needed to correctly calculate the relative humidity : there are dependencies between the sensors

So in order to handle this flexibility, I took the following approach:
* the class `sensorDeviceCollection` contains an array of all possible sensor devices known by the firmware.
* after booting, the software will detect the presence or absence of each known device.
* each sensorDevice, eg `battery`, `bme680`, `tsl2591` has a common basic functionality by deriving its class from sensorDevice. But the actual implementation of member functions such as `isPresent()`, `startSample()`, `samplingIsReady()` can be different. 

In order to make all these sensorDevices work in parallel, in a non-blocking way, each sensorDevice also has a small stateMachine with state `sensorDeviceState` 

Then further, inside each sensorDevice, there are a fixed number of predefined `sensorChannels`, eg. the BME680 has `temperature`, `relativeHumidity` and `barometricPressure`.
Each of the channels have their own (over)sampling settings, eg you may want to sample temperature every hour, but barometer only once per day.

Finally it's also sensorChannels which are shown on the display, where the user can choose up to 4 channels to be shown.