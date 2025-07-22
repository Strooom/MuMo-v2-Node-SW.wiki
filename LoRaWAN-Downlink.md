tbd

#Setting a sensor via the CLI or Downlink
When configuring a sensor, either via the CLI or via a LoRaWAN Downlink message, you always provide the following parameters
<deviceIndex> <channelIndex> <outputFreqency 0..13> <oversampling 0..3>

Example using the CLI : `ss 2 0 0 4` : sets the BME680 (device #2), temperature (channel #0) to output no oversampling and output every 10 minutes 
Example using Downlink : using port **2**, send 02 00 00 04

Note : when configuring sensors via the Downlink, you can combine several configurations in a single message, to speed up configuring the whole device.
Note : when sending a downlink via 'Messaging' in 'The Things Network' console, it expects hexadecimal bytes. So to send (eg) the value of 12 (one output every day) you need to send 02 00 00 0C