I suppose I could run my own gateway and grab the data direct from that but as a start I will use the Things network [The Things Network](https://www.thethingsnetwork.org/). 

The three components are:
* Devices
* Gateways
* Applications

And there are integrations and payload formats, the message can be re-formatted as it travels through TTN and before it is made available to the application.

The messages go from devices to gateways and then to applications. All messages are encrypted and there are access keys for device to gateway and from application to end user. Don't give out the access keys or store them in Github.