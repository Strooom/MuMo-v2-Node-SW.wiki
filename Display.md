The display can show 3 different sensorChannels. These 3 'lines' are numbered 0 .. 2 from top to bottom. You can define which channel is shown on which line through the CLI of via a LoRaWAN downlink using following parameters

<line# 0..2> <deviceIndex> <channelIndex>

Example via CLI : sd 0 2 0 will set the top line (#0) to BME680 (device #2) temperature (channel #0)
Example via Downlink : send on port **1** data 00 02 00

Note: multiple lines may be configured in a single Downlink message

Note: when configuring the display to show a sensorChannel, make sure this channel is also enabled (outputting measurements). Showing a sensorChannel which is disabled will show value 0.