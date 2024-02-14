# 1. Installation
- Can be done using two different methods:
   - [ESPHome with cli.](https://github.com/Hasatio/esphome/wiki/ESPHome#1-esphome-cli) Requires [Python](https://www.python.org/downloads/) and [Git](https://git-scm.com/downloads) installation.
   - [ESPHome with Home Assistant.](https://github.com/Hasatio/esphome/wiki/ESPHome#2-esphome-homeassistant) Requires [Home Assistant](https://github.com/Hasatio/esphome/wiki/Home-Assistant) installation.

# 2. Create/Edit yaml files
- Esphome uses file with "yaml" extension. [example](https://github.com/Hasatio/esphome/blob/main/yaml/hydroponics_with_devkitl.yaml) or [example](https://github.com/Hasatio/esphome/blob/main/yaml/hydroponics_another_esp.yaml) yaml file can be downloaded and used with personal arrangements. Or [you can create](https://github.com/Hasatio/esphome/wiki/ESPHome#2-new-yamlproject-file) and edit your own yaml file using the examples.
- Edit the ssid and password in the Wifi section in the yaml file according to your own network.

# 3. [Upload the program on the device you are using.](https://github.com/Hasatio/esphome/wiki/ESPHome#3-upload-device)

# 4. Connections

- Make the i2c connection using the QWIIC cable or otherwise by plugging it into the socket of the ESP device to be used with the water quality control card.
- Supply 12-24V (motor operating power) power to the water quality control card and supply the power required by the ESP device to the card.
- Connect the cables of the motors used to their respective locations on the water quality control card.
- Connect the hoses of the motors used.

# 5. Calibration
