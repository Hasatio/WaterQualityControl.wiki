# 1. Installation
- Can be done using two different methods:
   - [ESPHome with cli.](https://github.com/Hasatio/esphome/wiki/ESPHome#1-esphome-cli) Requires [Python](https://www.python.org/downloads/) and [Git](https://git-scm.com/downloads) installation.
   - [ESPHome with Home Assistant.](https://github.com/Hasatio/esphome/wiki/ESPHome#2-esphome-homeassistant) Requires [Home Assistant](https://github.com/Hasatio/esphome/wiki/Home-Assistant) installation.

# 2. Create/Edit yaml files
- Esphome uses file with "yaml" extension. The sample yaml file [here](https://github.com/Hasatio/esphome/blob/main/yaml/hydroponics_with_esp32-devkit-l.yaml) for use with the water quality control card ESP32-Devkit-L or [here](https://github.com/Hasatio/esphome/blob/main/yaml/hydroponics_another_esp.yaml) for use with another ESP card, can be downloaded and used with personal arrangements. Or [you can create](https://github.com/Hasatio/esphome/wiki/ESPHome#2-new-yamlproject-file) and edit your own yaml file using the examples.
- Edit the ssid and password in the Wifi section in the yaml file according to your own network.

# 3. [Upload the program on the device you are using.](https://github.com/Hasatio/esphome/wiki/ESPHome#3-upload-device)

# 4. Connections

- Make the i2c connection using the QWIIC cable or otherwise by plugging it into the socket of the ESP device to be used with the water quality control card.
- Supply 12-24V (motor operating power) power to the water quality control card and supply the power required by the ESP device to the card.
- Connect the cables of the motors used to their respective locations on the water quality control card.
- Connect the hoses of the motors used.

# 5. Calibration
- Make liquid connections at the inlet of the engines and direct the hose end coming out of the pump to a graduated cylinder container or a container on a precision scale.
- The calibration can be started by writing the "pump_calib_gain" value of the engine to be calibrated as "0" in the yaml file. To get more accurate data, before installing the program, if the calibration process is installed on a precision scale, tare the scale. Or if a graduated cylinder container is used, make sure that it is empty.
- Once the program is loaded into the ESP device, the engines to be calibrated will start to run for 120 seconds.
- Write the obtained ml or half of the weight value on the precision scale (for ml/min value) to the "pump_calib_gain" value section of the relevant engine in the yaml file.
- It is recommended to perform the calibration test twice to be sure.
- By sending a "2" signal to "pump_mode" you can stop the motor calibration process to prevent a mishap or start over.
- If there is no liquid in the pump and hoses, run the calibration mode temporarily until liquid comes out of the engine outlet hose and then stop the engine. If a graduated cylinder container is used, empty it completely, or if a precision scale is used, tare it. By restarting the esp device, you can run the calibration to obtain more accurate data.