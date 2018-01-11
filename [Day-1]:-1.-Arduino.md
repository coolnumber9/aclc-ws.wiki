# Welcome to the Arduino World!
## Intro Guide
- **Arduino** makes it as easy as possible to program tiny computers called microcontrollers, which are what make objects interactive.
- Examples of devices and embedded systems everyday. 
- **Sensors** listen to the physical world.
- **Actuators** take action in the physical world.
- **Microcontrollers** listen to sensors and talk to **actuators**.
- Remember: 
  > ### **Arduino can make our projects responsive, but only us can make them beautiful**. 

- **Workshop:** Background material on programming and electronics are kept to a minimum to focus on hands-on learning. Later on, references will be provided if participants want deeper understanding.

***
## Familiarization of the Parts provided by the kit
- Arduino Uno
![arduinouno](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/parts-arduino-uno.png)
- Battery snap 
- Breadboard
![breadboard-image](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/parts-bb.png)
- Capacitors
![caps](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Capacitors.png)
- DC Motor
![dcmotor](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/DC-motor.png)
- Diode
![diodes](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Diodes.png)
- H-Bridge
![h-bridge](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/H-Bridge.png)
- Jumper wires
- Light Emitting Diodes (LEDs)
![leds](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/LEDs.png)
- Liquid Crystal Display (LCD)
- Male header pins
- Photoresistor
![photo-resistor](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Photoresistor.png)
- Potentiometer
![potentiometer](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Potentiometer.png)
- Push buttons
![pushbutton](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/PushButton.png)
- Resistors
![resistors](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/parts-resistor.png)
- Servo motor
![servomotor](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Servo-Motor-only.png)
- Temperature sensor
- Transistor
![transistor](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Transistor.png)
- USB cable (sometimes called the printer cable)

***
# Setting Up the IDE
## Instructor's Guide:
> **Discover What:** Toolset for Coding - Integrated Development Environment

> **Time:** --to be filled out--

> **Note: The following are just bullets to guide the instructor on what to speak.**
- What is an IDE?
- Installing the IDE
- Provide the link
  - arduino.cc/download
- Prepare the Arduino UNO and USB cable. Do not plug / connect them yet.
- Online version of the guide can be found at: arduino.cc/guide

***
## Installation of Arduino IDE in WINDOWS
1. Download, extract the zipfile.
2. Connect the Arduino to your computer with the USB cable. Arduino draws power from either the USB connection to the computer or from a dedicated external power supply. Note that the green power LED (labeled ON) should turn ON.
3. Proceed with the Driver installation.
   - FTDI USB Drivers needed?
4. Find the COM Port assigned by Windows in the Device Manager.
![device-mgr](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/DeviceManager.png)
***

## Connecting and Communicating with the Arduino
- This will validate the IDE and Driver installation.
- Make sure that the computer can talk to the board.

1. Make sure the computer and Arduino is connected via the USB cable.
2. Launch Arduino IDE.
![launch-ide](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Run-IDE.png)
3. Based on the **COM Port** assigned by Windows (see previous section), select the correct COM port number.
![select-com-port](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/COM-Port.png)
4. Select your Board **(Arduino UNO/Genuino)**. If your board is different, select the appropriate board.
![board-selection](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Board-Selection.png)
5. Read the Board ID. 
You should see a similar dialog box as shown below. 

  * This means the computer and Arduino can now talk to each other.
![read-board-id](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Read-Board-ID.png)
6. Next, validate if you can '**Upload**' a '**Sketch**' - (what they call code/program in Arduino). Navigate to the built-in LED Blink example sketch. Go to **FILE>EXAMPLES>01.BASICS>BLINK**. 
![sketch-sample](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Sketch.png)
7. Arduino compiles the code and uploads it to the Arduino board. If successful, you will see 'Done uploading' info at the bottom window.
![done-uploading](https://github.com/coolnumber9/ce-rc-summer/blob/master/imgs/Done-Uploading-Sketch.png)