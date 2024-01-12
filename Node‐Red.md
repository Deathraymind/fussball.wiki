Certainly, I can help improve your documentation for setting up a flow in Node-RED. Here's a more organized and clear version of your instructions:

**Setting up the Flow in Node-RED**

1. Access the Node-RED dashboard by navigating to the IP address of your server and port 1880 in your web browser.

2. Create the first flow as shown in the image below:

![Flow One](https://github.com/Deathraymind/fussball/blob/main/Pictures/Flow-One.png)

3. Set up the input from the MQTT Server. Configure the MQTT server information in the input node as follows:

![MQTT Server Info](https://github.com/Deathraymind/fussball/blob/main/Pictures/MQTT%20Server%20Info.png)

4. To parse and format the incoming data, add a "Change" node. Configure its settings as follows:

![Change Settings](https://github.com/Deathraymind/fussball/blob/main/Pictures/Change%20Settings.png)

5. In the "Expression Editor" of the "Change" node, set the JSON to the following:

```json
{
   "bluescore": msg.payload.bluescore,
   "redscore": msg.payload.redscore
}
```

6. To send the formatted data to the database, add another MQTT output node. Configure its settings to connect to the MQTT server:

![MQTT Server Info (Output)](https://github.com/Deathraymind/fussball/blob/main/Pictures/MQTT%20Server%20Info.png)

7. Make sure to set the measurements. This defines the table that will be created in InfluxDB and is needed to access data from Grafana.

8. Additionally, ensure that the following JSON structure is used to create the data keys "bluescore" and "redscore" at the beginning. These keys specify the columns where the specified data will be displayed:

```json
{
   "bluescore": msg.payload.bluescore,
   "redscore": msg.payload.redscore
}
```

By following these steps, you can set up a Node-RED flow to receive, format, and send data from an MQTT server to a database. This data can then be accessed and visualized using Grafana.