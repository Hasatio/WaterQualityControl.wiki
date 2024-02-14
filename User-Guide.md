# 1. About

It has 2 4-channel analog-to-digital converter sensors (ADS1115), 1 8-channel digital input/output expander (MCP23008), 1 16-channel pwm/servo driver (PCA9685) and 3 motor drivers (DRV8870).

- ADC:

1 channel directly measures card supply voltage, (Voltage_Power)
1 channel is connected to the TEMP terminal and measures the liquid temperature according to the data coming from the sensor (PT1000) connected here, (Water_Temp)
It is connected to the 2-channel LEVEL terminal and measures the percentage of the liquid level according to the data coming from the sensors connected here, (Level_Percentage).
The remaining 4 channels are connected to header outputs;
1 of them is ph sensor (PH), 1 is ec sensor (EC) and the remaining 2 are general (Analog_Input) reading in case analog is needed. There is no specific order of the connections, the order of the pH and EC sensors is specified in the yaml file, and the remaining 2 are configured as general outputs by the program.

- I/O:

The first 4 channels are connected to the input (Digital_Input) terminal and the other 4 channels are connected to the output (Digital_Out) terminal.

- PWM:

The first 6 channels are connected to the motor drivers.
The last 8 channels are connected to servo header outputs.

- Engine Drivers:

The motor operates according to the received PWM. While two motors can be connected to each motor driver, only one output can be given, and therefore 2 motors cannot operate at the same time in each driver.
The outputs of each driver operate sequentially and if there is an operation, the 1st output is activated. If there is no transaction/finished transaction at the 1st output, the 2nd exit is activated in case there is a transaction.

In other words, the 1st, 3rd and 5th out of 6 engine outputs have priority over the 2nd, 4th and 6th. Outputs 2 may work when 1st is not working, 4th when 3rd is not working, and 6th when 5th is not working. Making the engine connections by paying attention to this rule will make things easier.

# 2. Usage

## Homeassistant

By following the ESPHome path in Settings-Devices and services-Integrations on the home assistant, you can access the added device and check what is written in the yaml file.

![image](https://github.com/Hasatio/WaterQualityControl/assets/17097350/4b45b50c-bc17-4964-8725-86b8b8d9674c)

## Web Server

"Local address of the device on the modem: port" (standard port setting is 80, but if changed, the port number written in the web server section of the yaml) or by adding ".local" to the device name and opening the connection through the browser, accessing the added device and checking what is written in the yaml file. can be provided.

![image](https://github.com/Hasatio/WaterQualityControl/assets/17097350/984e2cfe-4118-4ab5-b3e4-c223bcce09d1)
