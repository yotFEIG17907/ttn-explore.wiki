_This is obsolete, it concerns the V2 network_

This was a breeze to set up and register to my account on the Things Network.

The ID of my gateway is XXXXXXXXXXXXXX as specified here: https://www.thethingsnetwork.org/docs/gateways/thethingsindoor/
This is the number to enter into the Gateway ID field.

Now to connect the T&H Sensor. So the Gateway was registered but I haven't figured out how to get the sensor data through the gateway. Nothing seems to happen.

So I went back to the Radiobridge Console and added my gateway there. And the device had already been registered through the RadioBridge console. [https://console.radiobridge.com](https://console.radiobridge.com)

The sensor did not appear to be configured so I stumbled through this and set it up to report every 5 minutes and sure enough it is sending a message about every 5 minutes. The next problem of course is how to decode the data. Here is a sample.
`14010927311d1027400000`

With the magnet I can trigger it to send a test message and I see the test message but it hasn't updated the device status. Also, I'm not seeing any metadata with the message, like where does it identify the gateway the message was received on, or what channel it used?

So looking at this more closely, what I thought where the temperature reports I believe are actually Supervisory messages. The sampling period might set the temperature reports. I need to read the manual for the sensor itself.

So… I had set the sensor type in the RadioBridge console to be "Generic" cos I couldn't find the entry for the Air Temp and Humidity sensor. But then I found it and set it properly and lo and behold now the messages are decoded for me and I see the temp and humidity. And Device Status started showing something sensible. But… the user guide is still useful because it provides a description of the message which will be needed when I write my application to log the temp and humidity.

### Concept of operations.

1. The gateway is merely a packet forwarder and doesn't decrypt. I think any gateway that picks up the LoRA signal can forward packets from any sensor. But the packets are encrypted.
2. But…to see the data an "application" is required and then the devices are registered with that application which has the effect of authorizing it to see the data; and this involves entering the device's unique ID and its "key" -- the string used to encrypt the packets.
3. The RadioBridge console is one such application; it gets the data for all devices registered with it, decodes and re-formats it for display. The raw message and all the metadata is hidden by the console application. 
4. The console has a RESTful API that I think would provide access to the raw message.
5. If it doesn't matter what gateway a message comes in on I'm still not sure why the console needs to be told about the gateway, maybe it doesn't? -- QUESTION.
6. In theory, I could make a separate application under my own account and register the sensor also with it; can a sensor be registered with multiple applications? If I did that would I see the raw message with the metadata; there would need to be a generic handler  to do this; perhaps TTN provides these.
7. If nothing else, the radiobridge console needs a gateway so it can send messages back to the device. Device to the server is the uplink and server to device is the downlink.

After getting the gateway and sensor working through the RadioBridge console I switched both of them to direct associated with TTN. And they are both working again. And I can see traffic. Need to add something to format the messages or to send them on to an application that can process and store the data; and then start to build a record of temp and humidity.

