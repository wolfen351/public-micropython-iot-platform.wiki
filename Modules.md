This page collects documents about the specific modules.

## Modules

Supported Modules

* [ac_remote](modules/ac_remote) - This presents a simple UI on a touchscreen (ILI9341 XPT2046) to be the remote control unit for a air conditioner.
* [binary_clock](binary_clock) - This presents a nice little binary clock UI on a touchscreen (ILI9341 XPT2046).
* [builtin_button](builtin_button) - This exposes the built in button on many of these development boards to mqtt etc
* [dht11](dht11) - This reads the temperature and humidity from a DHT11 sensor
* [dht22](dht22) - This reads the temperature and humidity from a DHT22 sensor
* [ds18b20](ds18b20) - This reads the temperature from a DS18B20 sensor
* [four_button](four_button) - This exposes 4 buttons on a board to mqtt etc (Currently used by the esp32r4v3 board)
* [four_relay](four_relay) - This exposes 4 relays on a board to mqtt etc (Currently used by the esp32r4v3 board)
* [gps](gps) - This reads the GPS data from a GPS module
* [home_assistant](home_assistant) - This sends data and receives commands to/from a home assistant instance via mqtt (Auto discovery etc is supported)
* [ledstrip](ledstrip) - This controls a WS2812B LED strip
* [ledstrip_remote](ledstrip_remote) - This presents a simple UI on a touchscreen () to be the remote control unit for a WS2812B LED strip.
* [lilygo_battery](lilygo_battery) - This exposes the battery voltage and charging status of a LilyGo T-OI-PLUS board
* [mosfet](mosfet) - This exposes the 4 mosfets on this great little board to mqtt etc
* [mqtt](mqtt) - This sends data and receives commands to/from a mqtt broker
* [ntp](ntp) - This adds ntp support (currently fairly primitive)
* [ota](ota) - This adds in OTA update support. You will need a web server to host the update packages
* [pir](pir) - This reads the data from a PIR sensor
* [relay](relay) - This controls a relay
* [temphistory](temphistory) - This stores a history of temperature readings, saved locally on the board and sends it to mqtt and the web
* [thingsboard](thingsboard) - This sends data and receives commands to/from a thingsboard instance via mqtt
* [touchscreen](touchscreen) - This adds a touchscreen support to the board
* [us_range](us_range) - This allows the board to read data from a US-100 ultrasonic range sensor
* [wdt](wdt) - This exposes the WDT function on the board, so you can reset the board if it locks up
* [web](web) - This enables the board to have a web ui including configuration of wifi and all modules can contribute and use the web ui
* [wifi](wifi) - This enables the board to connect to wifi
