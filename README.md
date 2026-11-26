# CLIMAX POT Digital Twin (web)

Digital twin of a self-watering smart pot that measures its own soil nutrients. Built with Unity (WebGL).

- **Simulation**: the pot waters, feeds and closes its rain roof by itself; time can be sped up.
- **ESP32 live**: shows a real ESP32 pot through the MQTT broker `test.mosquitto.org` (WebSocket, port 8081), topic `climaxpot/pot1`.
