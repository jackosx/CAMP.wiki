The Pi broadcasts its own Wifi Access Point, and hosts the MQTT broker. 

Originally, the Mosquitto MQTT broker was running on our synthesizer machine, allowing the ESP32 units to tie in over our home WiFi network. This setup was problematic as soon as we began testing on campus. First, it was a hassle to reconfigure the ESP32 units to connect to the Tufts network. Once connected, we were unable to send MQTT messages over the network. 

Introducing the Pi as the MQTT broker solved both of these issues. Configuring it to broadcast as an Access Point gave the ESP32 units a single portable network to latch onto and transmit MQTT messages over. 


The main bump introduced to our development process by the new setup was needing to disconnect our laptops from our home Wifi to the Pi access point without internet in order to receive MQTT messages. Following [these set[s](https://imti.co/iot-wifi/) we configured the Pi to link to our home network, while also broadcasting as an Access Point for the ESP32s. Now our laptops and the ESP32 units can all communicate via MQTT through the Pi.