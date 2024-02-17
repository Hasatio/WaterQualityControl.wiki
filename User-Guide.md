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

## 1. Homeassistant

By following the ESPHome path in Settings-Devices and services-Integrations on the home assistant, you can access the added device and check what is written in the yaml file.

![image](https://github.com/Hasatio/WaterQualityControl/assets/17097350/4b45b50c-bc17-4964-8725-86b8b8d9674c)

## 2. Web Server

"Local address:port" (standard port setting is 80, but if changed, the port number written in the web server section of the yaml) or by adding ".local" to the device name and opening the connection through the browser, accessing the added device and checking what is written in the yaml file. can be provided.

![image](https://github.com/Hasatio/WaterQualityControl/assets/17097350/984e2cfe-4118-4ab5-b3e4-c223bcce09d1)

## Information

- Digital_Out: Sets digital outputs 0-1. If it is 1, the output is 5v. If it is 0, the output is gnd.

- Pump_Calib_Gain: Pump specification in ml/min. If it is unknown, 0 can be written and the [calibration](https://github.com/Hasatio/WaterQualityControl/wiki/Setup#5-calibration) process can be started.

- Pump_Type: If it is 0, the pump is not connected. If it is 1, the pump is connected in dosage mode. If it is 2, the pump is connected in circulation mode.

- Pump_Mode: Sets the pump mode. If mode is 0, pump operation is not affected. At 1, the pump starts to work until the quantity is finished and the pump stops after the quantity is completed. In mode 2, the pump stops immediately and if the mode is 1 again, it continues where it left off until the amount is exhausted.

- Pump_Status: If it is 0, the engine is stopand the pump has never been activate. If it is 1, the pump is working. If it is 2, the pump has completed the set amount and the pump is stopped. If it is 3, the engine is interrupt.

- Pump_Dose: Sets the dose amount. If the pump mode is 0 and the pump is not active, the amount takes an integer value.

- Pump_Circulation: Sets the circulation amount. If the pump mode is 0 and the pump is not active, the amount takes an integer value.

- Pump_Total: It shows the total amount of pump operation. The float part shows the amount in milliliters, and the integer part shows the amount in liters.

- Pump_Reset: Resets the pump total.

- Servo_Mode: Sets the servo mode. If it is 1, the servo works, if it is 0, it stops.

- Servo_Position: Sets the servo position. It adjusts the PWM in duty amount according to the percentage value it receives.