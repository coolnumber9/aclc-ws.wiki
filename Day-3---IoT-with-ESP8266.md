> Notes here are mostly borrowed from BitStoc Electronics content/materials.

***

# ESP8266 Overview
The ESP8266 WiFi Development Board is an all-in-one microcontroller + WiFi platform that is very easy
to use to create projects with WiFi and IoT (Internet of Things) applications. The board is based on the
highly popular ESP8266 WiFi Module chip in an ESP-12 SMD footprint. This WiFi development board
contains all the needed parts for the ESP12 to function such as a USB to serial chip to bootload and
upload codes, 3.3V regulator and logic level converter circuit so you can immediately upload codes and
connect your circuits!

![HW-Overview](https://github.com/coolnumber9/aclc-ws/blob/master/images/1.HardwareOverview.png)

The ESP8266 WiFi Development board pins out a 3.3V and GND port and the Serial Communication pins
Tx and RX although let’s leave those pins for now. The board pins out the SPI/i2C pins and many general
pupose I/O’s.

There are 9 Digital Input & Output pins for general use and labeled as (GPIO16) D0, (GPIO5) D1, (GPIO4)
D2, (GPIO0) D3, (GPIO2) D4, (GPIO14) D5, (GPIO12) D6, (GPIO13) D7, (GPIO15)D8.
The board has 1 Analog Input pin labeled as (ADC) A0.

## HW Requirements
* ESP8266 WiFi Development Board
* USB A to micro B cable
* Breadboard
* Connecting Wires
* LED
* Resistor

## Setting Up the IDE
The easiest way to program the WiFi ESP8266 Development board is through the Arduino IDE. Install the latest Arduino IDE from https://www.arduino.cc/en/Main/Software. After installing the latest version of the IDE, follow the steps below.
1. Start Arduino IDE and go to **File>Preferences**.
![IDE-Preferences](https://github.com/coolnumber9/aclc-ws/blob/master/images/IDE-Preferences.png)

2. At the bottom part find the **Additional Boards Manager URLs** textbox and then encode the following link.
`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

![IDE-Preferences-2](https://github.com/coolnumber9/aclc-ws/blob/master/images/IDE-Preferences2.png)

3. Click OK to close the Preferences Tab.

4. Go to **Tools>Board>Boards Manager**. Scroll down below and you should see the esp8266 by ESP8266 Community column board installation. Click on the dropdown menu and choose the latest stable release and then Install. Wait for the installation to finish and your esp8266 board will be listed in the compatible boards.
![Boards-Manager](https://github.com/coolnumber9/aclc-ws/blob/master/images/IDE-BoardsManager.png)
![Boards-Manager-2](https://github.com/coolnumber9/aclc-ws/blob/master/images/IDE-BoardsManager2.png)

## Install the USB driver
Install the USB driver of the USB-to-Serial converter chip used by the dev board. Head on to either of the following links to download the driver. Then, install the driver.
* https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
* http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41

After installing the USB to Serial driver, the board will be recognized by the Arduino IDE and we are now ready to program the ESP8266 Development board!

***
# I. Test Project: Blink a LED
## 1. Wiring Guide
Construct the circuit below. Note that the long leg of the LED is on the right side and connected to the
330 ohm resistor. The short left leg of the LED is connected to GND of the board.
![WiringDiagram](https://github.com/coolnumber9/aclc-ws/blob/master/images/BlinkLED-WiringDiagram.png)

Now in your Arduino IDE go to Tools>Board and click on the **NodeMCU 1.0 (ESP-12E Module)**. Then go
to **Tools>Port** and select the COMxx number where your CP210x USB to Serial chip is installed.
![IDE-COM-Port](https://github.com/coolnumber9/aclc-ws/blob/master/images/IDE-COM-Port.png)

## Upload the Code
Create a new Arduino sketch by going to File>New . Copy the code below and paste it in the Arduino
IDE. Compile the code and save it to your desired location.
```C
/*
Test blink of an LED connected to pin D7 to know that the board is working
*/

void setup() {
  pinMode(13, OUTPUT); //Set the pin D7 of the board to output to give out a signal.

}

void loop() {
  digitalWrite(13, HIGH); //turns the pin D7 to HIGH therefore turns ON the LED.
  delay(1000); //wait for 1 second (1000ms)
  digitalWrite(13, LOW); //turns the pin D7 to LOW therefore turns OFF the LED.
  delay(1000); //wait for 1 second (1000ms)
}
```

Upload the code to the ESP8266 WiFi Development board by clicking on the arrow Upload button.

After uploading the code, you should see that the red LED will turn ON and OFF every second. Yey! 