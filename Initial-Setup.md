

# Easy Raspberry Pi IoT Server

**Introduction:**  
This written guide corresponds to our video tutorial on setting up a Raspberry Pi IoT server using MQTT, Node-RED, InfluxDB, and Grafana. These applications will run inside Docker containers, making it an ideal introduction if you haven't worked with containerized applications before.

**Video Tutorial:**  
Before you begin, we recommend watching our video tutorial on creating a Raspberry Pi IoT server for a better understanding of the setup process. You can watch the tutorial [here](https://www.youtube.com/watch?v=_DO2wHI6JWQ).

**Prerequisites:**  
- Raspberry Pi 4 with Raspbian OS 64-bit Lite, running in headless mode via SSH.

**Step 1: Update Your System**  
Ensure your Raspberry Pi is up to date by running the following commands:

```shell
sudo apt update
sudo apt upgrade
```

**Step 2: Download IoTStack and Reboot**  
Download IoTStack with the following command and then reboot your Pi:

```shell
curl -fsSL https://raw.githubusercontent.com/SensorsIot/IOTstack/master/install.sh | bash
sudo shutdown -r now
```

**Step 3: Access the IoTStack Menu**  
After your Pi is back online, SSH back in and access the IoTStack menu. Navigate to the IoTStack folder and run the menu script:

```shell
cd IOTstack/
./menu.sh
```

In the menu, use the arrow keys to navigate, and press Space to select. Press Enter to build the `docker-compose.yml` file. Ensure you select the following components:

- Grafana
- InfluxDB
- Mosquitto
- Node-RED
- Portainer-CE

**Step 4: Start the Containers**  
Start all these containers using the "Start Stack" command. The first time you do this, it might take some time as it downloads everything. Verify that everything is running with:

```shell
docker-compose ps
```

**Step 5: Create an InfluxDB Database**  
To create an InfluxDB database, enter the InfluxDB Docker container and add the database with the following commands:

```shell
docker exec -it influxdb influx
CREATE DATABASE sensor_data
quit
```

**Step 6: Configure Applications**  
Now, navigate to the web interfaces for the applications you need to configure, as demonstrated in the video tutorial.

**Node-RED JSON Interpreter:**  
For Node-RED, use the following JSON interpreter:

```json
{
    "temperature": msg.payload.t,
    "pressure": msg.payload.p,
    "humidity": msg.payload.h,
    "gas": msg.payload.g
}
```

**Step 7: Verify Data in InfluxDB**  
To check if data is being written to the database, use the following commands:

```shell
docker exec -it influxdb influx
USE sensor_data
show measurements
select * from sensor_data
quit
```

That's it! You've successfully set up a Raspberry Pi IoT server using MQTT, Node-RED, InfluxDB, and Grafana within Docker containers.

