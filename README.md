<img src="images/banner.svg" alt="esp32-sensor-network" width="100%">

### Small sensors that pass temperature, humidity and air pressure to each other until a Raspberry Pi saves it.

**Status:** Finished. First-year project, made with a team of five.

## Run it

1. Open `sensor_node/sensor_node.ino` in the Arduino IDE and install the libraries painlessMesh, Adafruit BME280 and Arduino_JSON.
2. Set your own `MESH_PASSWORD`, and give every board its own `nodeNumber`. Then upload it.
3. On the Raspberry Pi, install nmap and [painlessMeshBoost](https://gitlab.com/painlessMesh/painlessMeshBoost), join the Wi-Fi of the mesh and start `python3 pi/receiver.py`.
4. For the dashboard, import `node-red/flows.json` in Node-RED. It needs the node-red-dashboard and serialport nodes.

## What it can do

- Every ESP32 sends its values every 5 seconds
- Boards pass on each other's messages, so not every board has to reach the Pi
- LEDs show the number of the board in binary
- The Pi finds the mesh, saves everything in SQLite and starts again when it stops
- Shows graphs in Node-RED

## What is still open

- The dashboard reads from the serial port, not from the database
- Not run on real boards again after I cleaned up this copy

---

<sub>Made by [thatdudeyoudontknow](https://github.com/thatdudeyoudontknow)</sub>
