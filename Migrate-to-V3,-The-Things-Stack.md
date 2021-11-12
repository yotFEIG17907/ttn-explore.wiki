Forced to do this because the V2 network is being shutdown Dec 31 2021.

Step 1 was to look at the current state of things, took me a while to find the old V2 Console [https://v2console.thethingsnetwork.org](https://v2console.thethingsnetwork.org) This is going to shut down Dec 2021 but I need to see it so I can gather information on what I have right now; stuff that will be needed to migrate.

The process is described here: [https://www.thethingsnetwork.org/docs/the-things-stack/migrate-to-v3/](https://www.thethingsnetwork.org/docs/the-things-stack/migrate-to-v3/)

Plan on migrating the application, then the gateways (I have at least 2) and then the devices.

1. Go to the new Console and choose North America: [https://console.cloud.thethings.network](https://console.cloud.thethings.network) and log in as me, using the TTN account I made a year ago.
2. Create a new application equivalent of the old one, relatively straightforward.
3. Migrate the Gateways, easy because I am using the Things Indoor Gateway. Just had to "Claim the gateway" which I think means that by supplying its EUI and the WiFi password from off the back I could establish ownership. Both of these were successful and I then had two gateways; there was a link to download a configuration file and I was thinking I would have to install this into the Gateway but no, simply by re-booting the gateway, it must have talked to its current server and magically configured itself and re-connected to the new V3 server. Both of them did that and I can see them in the console.
4. Migrate the end devices.... thought I hit a roadblock, registration needs LoraWAN version and other stuff I don't have for the RadioBridge sensors, but all I need to do is use the values that are used in V2 which they give right in the page. I just copied the DevEUI and so on for each sensor from V2 to V3, manually configuration works because I have only 3 sensors to migrate.
5. All three devices supposedly registered but no activity seen as yet. These devices need to talk to my local gateways and then that should forward the messages to TTN (Community).

Today 11/11/2021, the three devices are still reporting to the old network. I deleted the old applications, gateways and devices. There is no way they can continue uploading messages to the old network after this.

After doing this I rubbed the magnet over the side of the device and triggered it to report and now there is activity through both Gateways and the device itself. 2 out of the 3, nothing from 521a as yet.

Later 11/11/2021 -- later that same time finally got something from 521a.. So all three devices seem to be working through the gateways to the new console.
