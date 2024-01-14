Certainly! Here's a nicely formatted documentation for your GitHub repository:

# Node-RED MQTT Data to Database Documentation

## Introduction

This documentation provides a step-by-step guide on how to set up a Node-RED flow to retrieve data from an MQTT server and transform it for storage in a database. The process involves using an "Edit Change" node to parse and format the incoming MQTT data and then send it to a database. The key-value pairs extracted from the MQTT data will be used as the basis for your database entries.

### Prerequisites

Before you start, make sure you have the following prerequisites in place:

- Node-RED installed and running.
- MQTT server access and necessary credentials.
- A target database for storing the parsed data (e.g., MongoDB, MySQL, etc.).

## Node-RED Flow Setup

1. **MQTT Data Ingestion**

   - Begin your Node-RED flow by adding an MQTT input node to receive data from your MQTT server.

![](https://github.com/Deathraymind/fussball/blob/main/Pictures/flownoderedin.png)
   
2. **Edit Change Node Configuration**

   - After receiving the MQTT data, use an "Edit Change" node to manipulate and format the data as needed for your database.

   - Configure the "Edit Change" node as follows:
   
     - Set `msg.payload` to the value of an expression.
     - In the expression editor, you'll define the key-value pairs you want to extract from the MQTT data and format them as desired.
![](https://github.com/Deathraymind/fussball/blob/main/Pictures/Change%20Settings.png)

     For example, if your MQTT data looks like this:
     
     ```json
     {
       "value": 25.5,
       "redscore": 1,
       "bluescore": 2
     }
     ```

you're code would look like this 
```
    jsonDoc["value"] = 25.5;
    jsonDoc["redscore"] = 1; 
    jsonDoc["bluescore"] = 2; 
```

    #You can use the expression editor to extract and format the data like this:

```
     {
       "temp": msg.payload.value,
       "theredscore": msg.payload.redscore,
       "thebluescore": msg.payload.bluescore
     }
```
![](https://github.com/Deathraymind/fussball/blob/main/Pictures/Screenshot%20from%202024-01-14%2012-31-37.png)
     #The keys ("temp," "theredscore," "thebluescore") will be used as titles or keys in your database.

3. **Database Integration**

   - After formatting the data using the "Edit Change" node, you can send it to your target database for storage.

   - Configure the node to connect to your database and insert the formatted data as a new entry.

4. **Flow Deployment**

   - Deploy your Node-RED flow to activate it and start receiving MQTT data, formatting it, and storing it in your database.

## Conclusion

With this setup, you can efficiently pull data from an MQTT server, parse and format it using the "Edit Change" node, and store it in your chosen database. The key-value pairs extracted from the MQTT data will serve as the keys in your database for easy retrieval and analysis.

Feel free to customize this documentation for your GitHub repository to make it even more informative and user-friendly.