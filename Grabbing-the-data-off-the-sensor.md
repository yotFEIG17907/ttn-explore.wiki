I suppose I could run my own gateway and grab the data direct from that but as a start I will use the Things network [The Things Network](https://www.thethingsnetwork.org/). 

The three components are:
* Devices
* Gateways
* Applications

And there are integrations and payload formats, the message can be re-formatted as it travels through TTN and before it is made available to the application.

The messages go from devices to gateways and then to applications. All messages are encrypted and there are access keys for device to gateway and from application to end user. Don't give out the access keys or store them in Github.

## Software Architecture

All Python

One application receives uplink messages from TTN via mitt and writes to a database. It has these parts:
* Communication Class that sends messages to an interface
* Interface converts the incoming message to an internal format and forwards to a listener interface
* Listener implementation writes the messages to a database via an ORM.

Another application reads the database and provides the data as a JSON data source that can be read by Grafana:
* A web application - framework not yet determined, e.g. Flask (got experience with it and it uses SSL)

As described below Grafana can visualize any datasource that presents the appropriate interface. The example in the webpage
below is for a JSON datasource.

Links to protocol documents:
* The TTN MQTT API Reference: [TTN MQTT API Reference](https://www.thethingsnetwork.org/docs/applications/mqtt/api.html)
* The RadioBridge Common Message Fields: [https://radiobridge.com/documents/Common%20Sensor%20Messages.pdf](https://radiobridge.com/documents/Common%20Sensor%20Messages.pdf)
* The RadioBridge Temp-Humidity Sensor Message Fields: [RadioBridge Air Temp and Humidity Sensor Users Guide](https://radiobridge.com/documents/Wireless%20Air%20Temp%20and%20Humidity%20Sensor%20User%20Guide.pdf)

## Troubleshooting
When I started work on the separate application that creates the Data Source for Grafana and with the TTN application terminated or so I thought I noticed that the number of events continued to increase. Opening a terminal window "ps -ef | grep python" revealed there were two other instances of the lolevel_mqtt_2.py script running, one from Oct 23 and the other from Nov 1; this was even though PyCharm had been shut down. Clearly there is a problem that the programs had not stopped; maybe this explains the mqtt connection losses and the lost messages. I shut them both down and will start a new instance and see how it does.

While getting rid of the zombie processes was a good thing it didn't solve the problem. I have now reduced the keep alive from 900 seconds to 60 seconds (which is the default) and see how it does. Will also down the road try the storage integration which stores 7 days of data and offers a REST API to grab stored messages.

11/22/2020
Still dropping the connection maybe once or twice a day and losing at least one message. I created a topic on the ThingsNetwork forum to see if anyone else has experienced this.

## Running a python script in a conda environment with cron on OS X

[https://stackoverflow.com/questions/36365801/run-a-crontab-job-using-an-anaconda-env](https://stackoverflow.com/questions/36365801/run-a-crontab-job-using-an-anaconda-env)

## Useful Links
[http://oz123.github.io/writings/2019-06-16-Visualize-almost-anything-with-Grafana-and-Python/index.html]
(http://oz123.github.io/writings/2019-06-16-Visualize-almost-anything-with-Grafana-and-Python/index.html)