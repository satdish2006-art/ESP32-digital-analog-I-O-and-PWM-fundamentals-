# ESP32-digital-analog-I-O-and-PWM-fundamentals-
Aim 
To develop a basic ESP32 application using GPIO, ADC, PWM and serial monitoring. 
Learning Objectives 
•	Configure ESP32 GPIO as input/output. 
•	Read an analog voltage with ADC. 
•	Generate PWM using LEDC/analogWrite according to the installed Arduino-ESP32 core. 
•	Understand 3.3 V logic and pin restrictions. 
Required Components / Software 
•	ESP32 DevKit 
•	LED + 220/330 ohm resistor 
•	button 
•	10 kOhm potentiometer 
•	Breadboard 
•	USB cable 
Theory 
ESP32 GPIOs can be configured as inputs or outputs and the Arduino-ESP32 core provides GPIO, ADC and PWM APIs. Pin availability varies by board, so students should use the exact board pinout. ESP32 logic is 3.3 V; 5 V sensor outputs must not be connected directly to a GPIO unless properly level shifted. 
Connection / Tag Table 
Point 	Connection / Tag 	Purpose 
LED 	GPIO 2 -> resistor -> LED -> GND 	Output; use a safe GPIO for the selected board 
Button 	GPIO 4 -> button -> GND 	INPUT_PULLUP 
Potentiometer 	Wiper -> GPIO 34 or another ADCcapable input on the selected classic ESP32 board 	Use a 0–3.3 V range 
 
Procedure 
1)	Select the board in Arduino IDE and verify the serial port. 
2)	Wire the LED, button and potentiometer. 
3)	Upload the program. 
4)	Observe ADC values in Serial Monitor. 
5)	Press the button to enable/disable PWM brightness. 
6)	If the selected board differs, change GPIO numbers to match its pinout. Program / Logic 


<img width="642" height="463" alt="734126184-efe2c56c-bec0-43ff-8482-bf0e56fa6fd4" src="https://github.com/user-attachments/assets/aa5dbba9-a619-4f80-922a-33ae246eeaa8" />




Result 
The student successfully uses ESP32 GPIO, ADC and PWM in a simple control application. 
