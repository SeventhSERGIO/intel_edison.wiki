## Repository
`git clone https://github.com/SeventhSERGIO/intel_edison.git`
## MQTT
![](https://github.com/SeventhSERGIO/intel_edison/blob/master/img/MQTT.png)
### The Python client can be downloaded and installed from PyPI using the pip tool:
`pip install paho-mqtt`
### Updating the MQTT* C client library on the Intel® Edison board
` opkg install coreutils`

 `opkg remove paho-mqtt-dev`

 `opkg remove paho-mqtt --force-depends`

 `git clone https://github.com/eclipse/paho.mqtt.c.git`

 `cd paho.mqtt.c`

 `export prefix=/usr; make install`