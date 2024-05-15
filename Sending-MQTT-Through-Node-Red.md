### Callback Function Documentation

This documentation explains the functionality of a callback function used in our code. The function subscribes to the topic `allow` and processes messages to control servos based on the value of the `allow` field.

#### Callback Function Code

```cpp
void callback(char* topic, byte* payload, unsigned int length) {
    Serial.print("Message arrived [");
    Serial.print(topic);
    Serial.print("] ");
    
    String message;
    for (int i = 0; i < length; i++) {
        message += (char)payload[i];
    }
    Serial.println(message);

    StaticJsonDocument<128> doc;
    DeserializationError error = deserializeJson(doc, message);
    if (error) {
        Serial.print("deserializeJson() failed: ");
        Serial.println(error.c_str());
        return;
    }

    if (String(topic) == "allow") {
        allow = doc["allow"];
        Serial.print("Allow: ");
        Serial.println(allow);
    }
}
```

### Function Explanation

1. **Callback Signature**:
   - `void callback(char* topic, byte* payload, unsigned int length)`: This function is triggered when a message is received on a subscribed topic.

2. **Message Reception**:
   - The function prints the received message's topic and content.
   - It constructs the message string from the payload.

3. **JSON Deserialization**:
   - A `StaticJsonDocument` is used to deserialize the JSON message.
   - If deserialization fails, an error message is printed.

4. **Processing the "allow" Topic**:
   - If the topic is `allow`, it extracts the `allow` field from the JSON document.
   - If `allow` is set to `1`, it enables the corresponding functionality (e.g., opening servos).

### Node-RED Configuration

To send the appropriate messages to this callback function, follow these steps to create a Node-RED flow:

1. **Create a New Flow**:
   - Refer to the [Node-RED flow example](https://github.com/Deathraymind/fussball/blob/main/Pictures/buttonflow.png).

2. **Configure the Button**:
   - Open the button node configuration.
   - In the payload field, input the following JSON string:
     ```json
     {
         "allow": 1
     }
     ```
   - Click **Done**.

3. **MQTT Output Configuration**:
   - Set the topic to `allow`.
   - Ensure the server configuration matches the receive server settings.

4. **Deploy and Test**:
   - Set the button to a home page.
   - Access the Node-RED dashboard at `http://192.168.100.71:1880/ui`.
   - Click the button and check the serial output on the Arduino.

By following these steps, the Node-RED flow will send a message with the `allow` field set to `1` to the `allow` topic. The callback function on the Arduino will process this message and control the servos accordingly.