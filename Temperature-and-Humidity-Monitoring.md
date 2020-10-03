Client: Need sensor chip converts property to an electrical signal; -> I2C -> Microprocessor -> LoRa radio module.

Gateway: A microprocessor with a LoRa receiver connects to the internet and passes the readinsgs on to the "cloud" where they are logged and presented for display: average, trends, alerts etc. And one example of the cloud is the Things Network https://www.thethingsnetwork.org

Sensors:
There are many sensors BMC280 does temperature pressure and humidity. This connects to an Arduino which takes the sensor measurements and sends them out via LoRa module. This requires soldering and packaging.

Since the software is what interests me I chose to purchase a commercial H&T sensor: Digi-Key H&T LoRa sensor made by Radio Bridge. $69.

But,to get the data off it I need a LoRa gateway. I want to use a LoRa "Hat" on a Raspberry Pi 3 which I have spare. But… this is expensive. Turns out there is a Things Network official gateway for $84 from Adafruit Industries, so I ordered one of those on June 7th.

Another source is SensorPush, nicely packaged, each sensor is about $49; Bluetooth LE to an iPhone App; or to their own Gateway that talks BT to the sensors and WiFi or Ethernet to the internet and SensorPush's own cloud -- with a Dashboard etc.
