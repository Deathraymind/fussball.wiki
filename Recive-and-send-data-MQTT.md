I personally use the PubSubClient library for sending and receiving data from MQTT servers. They have great documentation here. 
[https://pubsubclient.knolleary.net/api#PubSubClient1](https://pubsubclient.knolleary.net/api#PubSubClient1)
Here is my rundown of the API 

Please look at the code in my repository to see this being used in actual code. 


# Arduino Client for MQTT - PubSubClient Library Documentation

**API Documentation**
Library version: 2.8

## Constructor

### PubSubClient ()
Creates an uninitialized client instance. You'll need to configure it before you use it.

```cpp
EthernetClient ethClient;
PubSubClient client;

void setup() {
    client.setClient(ethClient);
    client.setServer("broker.example.com", 1883);
    // The client is now configured for use
}
```

### PubSubClient (client)
Creates a partially initialized client instance. Server details must be configured before use.

```cpp
EthernetClient ethClient;
PubSubClient client(ethClient);

void setup() {
    client.setServer("broker.example.com", 1883);
    // The client is now ready for use
}
```

### PubSubClient (server, port, [callback], client, [stream])
Creates a fully configured client instance.

Parameters:
- `server`: IPAddress, uint8_t[] or const char[] - the server address
- `port`: int - the port to connect to
- `callback`: function* (optional) - a message callback function
- `client`: the network client to use (e.g., WiFiClient)
- `stream`: Stream (optional) - a stream to write received messages to

## Function

### boolean connect (clientID, [username, password], [willTopic, willQoS, willRetain, willMessage], [cleanSession])
Connects the client to the server.

Parameters:
- `clientID`: const char[] - the client ID
- `username`: const char[] (optional) - the username
- `password`: const char[] (optional) - the password
- `willTopic`: const char[] (optional) - the will topic
- `willQoS`: int (optional) - the will quality of service
- `willRetain`: boolean (optional) - whether the will should be retained
- `willMessage`: const char[] (optional) - the will message payload
- `cleanSession`: boolean (optional) - whether to connect with a clean session

Returns:
- `false`: connection failed
- `true`: connection succeeded

### void disconnect ()
Disconnects the client.

### boolean publish (topic, payload, [length], [retained])
Publishes a message to the specified topic.

Parameters:
- `topic`: const char[] - the topic to publish to
- `payload`: const char[], byte[] - the message to publish
- `length`: unsigned int (optional) - length of the payload (required if payload is byte[])
- `retained`: boolean (optional) - whether the message should be retained

Returns:
- `false`: publish failed (connection lost or message too large)
- `true`: publish succeeded

### boolean publish_P (topic, payload, [length], [retained])
Publishes a message stored in PROGMEM to the specified topic.

Parameters, Returns: Same as `publish`.

### boolean beginPublish (topic, length, retained)
Begins sending a publish message.

Parameters:
- `topic`: const char[] - the topic to publish to
- `length`: unsigned int - length of the payload to be sent
- `retained`: boolean - whether the message should be retained

Returns:
- `false`: publish failed (connection lost or message too large)
- `true`: publish succeeded

### int write (byte)
Writes a byte as part of a publish message.

### int write (payload, length)
Writes an array of bytes as part of a publish message.

### boolean endPublish ()
Finishes sending a message started with `beginPublish`.

### boolean subscribe (topic, [qos])
Subscribes to messages published to the specified topic.

Parameters:
- `topic`: const char[] - the topic to subscribe to
- `qos`: int (optional) - the quality of service to subscribe at

Returns:
- `false`: subscribe failed (connection lost or message too large)
- `true`: subscribe succeeded

### boolean unsubscribe (topic)
Unsubscribes from the specified topic.

Parameters:
- `topic`: const char[] - the topic to unsubscribe from

Returns:
- `false`: unsubscribe failed (connection lost or message too large)
- `true`: unsubscribe succeeded

### boolean loop ()
Processes incoming messages and maintains the connection to the server.

Returns:
- `false`: client is no longer connected
- `true`: client is still connected

### boolean connected ()
Checks whether the client is connected to the server.

Returns:
- `false`: client is not connected
- `true`: client is connected

### int state ()
Returns the current client state.

### PubSubClient* setCallback (callback)
Sets the message callback function.

### PubSubClient* setClient (client)
Sets the network client instance to use.

### PubSubClient* setServer (server, port)
Sets the server details.

### PubSubClient* setStream (stream)
Sets the stream to write received messages to.

### uint16_t getBufferSize ()
Gets the current size of the internal buffer.

### boolean setBufferSize (size)
Sets the size, in bytes, of the internal send/receive buffer.

### PubSubClient* setKeepAlive (keepAlive)
Sets the keep alive interval used by the client.

### PubSubClient* setSocketTimeout (timeout)
Sets the socket timeout used by the client.

## Other

### Configuration Options
Configuration options for the library:

- MQTT_MAX_PACKET_SIZE: Largest packet size in bytes.
- MQTT_KEEPALIVE: Keep alive interval in seconds.
- MQTT_VERSION: MQTT protocol version.
- MQTT_MAX_TRANSFER_SIZE: Maximum bytes passed to the network client.
- MQTT_SOCKET_TIMEOUT: Timeout when reading from the network.

### Subscription Callback
The client uses a callback function for handling incoming messages when subscribing to topics.

Callback function signature:
```cpp
void callback(const char[] topic, byte* payload, unsigned int length)
```

Parameters:
- `topic`: const char[] - the message topic
- `payload`: byte[] - the message payload
- `length`: unsigned int - length of the payload