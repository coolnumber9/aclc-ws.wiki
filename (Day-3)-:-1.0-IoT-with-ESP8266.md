> Notes here are mostly borrowed from BitStoc Electronics content/materials which are also built on top of other tutorials. I rephrased statements, updated some content (screenshots and texts), and added overall improvements.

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

There are 9 Digital Input & Output pins for general use and labeled as (GPIO16) **D0**, (GPIO5) **D1**, (GPIO4)
**D2**, (GPIO0) **D3**, (GPIO2) **D4**, (GPIO14) **D5**, (GPIO12) **D6**, (GPIO13) **D7**, (GPIO15) **D8**.
The board has 1 Analog Input pin labeled as (ADC) **A0**.

## HW Requirements
* ESP8266 WiFi Development Board
* USB A to micro B cable
* Breadboard
* Connecting Wires
* LED
* 330 Ohm Resistor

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
## Wiring Guide
Construct the circuit below. Note that the long leg of the LED is on the right side and connected to the
330 ohm resistor. The short left leg of the LED is connected to GND of the board.
![WiringDiagram](https://github.com/coolnumber9/aclc-ws/blob/master/images/BlinkLED-WiringDiagram.png)

Now in your Arduino IDE go to **Tools>Board** and click on the **NodeMCU 1.0 (ESP-12E Module)**. Then go
to **Tools>Port** and select the COMxx number where your CP210x USB to Serial chip is installed.

![IDE-COM-Port](https://github.com/coolnumber9/aclc-ws/blob/master/images/NodeMCU-COM-Port-5.png)

## Upload the Code
1. Create a new Arduino sketch by going to **File>New** . Copy the code below and paste it in the Arduino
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

2. Upload the code to the ESP8266 WiFi Development board by clicking on the arrow Upload button.

3. After uploading the code, you should see that the red LED will turn ON and OFF every second. Well done! 

***
# II. Test Project: Blink a LED over WiFi (WiFi Webserver)
1. Using the same circuit from the previous example, we will control the blink of the LED wirelessly through
WiFi connection. To do this, simply copy the code below and paste it in your Arduino IDE. You can also
create a new project file by opening up a new sketch from **File>New**.

```C
/*
* This sketch demonstrates how to set up a simple (local) Web server.
* It will turn an LED ON and OFF using WiFi Connection with commands:
* serverIP/gpio/0 , where serverIP is the IP address of the ESP8266 board and 0 is OFF
* serverIP/gpio/1 , where serverIP is the IP address of the ESP8266 board and 1 is ON
*/
#include <ESP8266WiFi.h>
const char* ssid = "__ENTER_YOUR_WIFI_SSID_HERE__";
const char* password = "__ENTER_YOUR_WIFI_ACCESS_PASSWORD_HERE__";

// Create an instance of the server
// specify the port to listen on as an argument
WiFiServer server(80);

void setup() {
  Serial.begin(115200);
  delay(10);
  
  // prepare GPIO2
  pinMode(13, OUTPUT);
  digitalWrite(13, 0);
  
  // Connect to WiFi network
  Serial.println();
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);
  
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  
  Serial.println("");
  Serial.println("WiFi connected");
  
  // Start the server
  server.begin();
  Serial.println("Server started");
  // Print the IP address
  Serial.println(WiFi.localIP());
}

void loop() {
// Check if a client has connected
  WiFiClient client = server.available();
  if (!client) {
    return;
  }

// Wait until the client sends some data
  Serial.println("new client");
  while(!client.available()){
    delay(1);
  }

// Read the first line of the request
  String req = client.readStringUntil('\r');
  Serial.println(req);
  client.flush();

// Match the request
  int val;
  if (req.indexOf("/gpio/0") != -1) {
    val = 0;
  }
  else if (req.indexOf("/gpio/1") != -1) {
    val = 1;
  }
  else {
    Serial.println("invalid request");
    client.stop();
    return;
  }
// Set GPIO2 according to the request
  digitalWrite(13, val);
  client.flush();
// Prepare the response
  String s = "HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n<!DOCTYPE HTML>\r\n<html>\r\nGPIO is now ";
  s += (val)?"high":"low";
  s += "</html>\n";

// Send the response to the client
  client.print(s);
// buttons to turn the LED ON (/gpio/1) or OFF (/gpio/0)
  client.println("<br><br>");
  client.println("Click <a href=\"/gpio/1\">here</a> turn the LED on pin 13 ON<br>");
  client.println("Click <a href=\"/gpio/0\">here</a> turn the LED on pin 13 OFF<br>");
  client.println("</html>");
  delay(1);
  Serial.println("Client disonnected");
}
```
2. Before you Compile and Upload the code provided above, change the WiFi access credentials of the following lines.
```C
#include <ESP8266WiFi.h>
const char* ssid = "__ENTER_YOUR_WIFI_SSID_HERE__";
const char* password = "__ENTER_YOUR_WIFI_ACCESS_PASSWORD_HERE__";
```
3. After setting up your WiFi name and password in the code, Compile and Upload the code to the board. Now open the Serial Monitor from the Arduino IDE by clicking the magnifying glass button at the upper right corner. 

![SerialMonitor](https://github.com/coolnumber9/aclc-ws/blob/master/images/SerialMonitor.png)

4. When you open the Serial Monitor set the baud to **115200**. Take note of the IP Address shown in your Serial monitor. For example: **192.168.1.5**. You should see an output like the one below.

![IPAddressOnSerialMonitor](https://github.com/coolnumber9/aclc-ws/blob/master/images/IPAddressOnSerialMonitor.png)

5. Now get a wireless-capable device (laptop/smartphone/tablet) and connect to the same WiFi Router access point where your ESP8266 WiFi Dev Board is connected.

6. From your wireless device, open your favorite web browser and type in the format: **“IP_Address”/gpio/1**, where in this example the IP_Address is **192.168.1.5**.

So in the browser we will type in **192.168.1.5/gpio/1** then hit Enter. With this URL you will see that the **LED connected to pin D7 (GPIO13)** will turn **ON**!

![GPIO-1-mobile](https://github.com/coolnumber9/aclc-ws/blob/master/images/mobile-gpio_1_close-up.png)

7. Next, type in **192.168.1.5/gpio/0** and you will see that **D7 (GPIO13)** will turn **OFF**! You can also click the “Click **here**” text to turn the **LED on and OFF**.

![GPIO-0-mobile](https://github.com/coolnumber9/aclc-ws/blob/master/images/mobile-gpio_0_close-up.png)

**Well done! You can now blink the LED over a WiFi connection!**

***
# III. Test Project: Ping a live website from the Internet
For this example we will be connecting to the Internet! And of course through WiFi! We will get a query on a live website on the internet to know that our ESP8266 WiFi Dev Board is connected and can send or receive data over the internet. 

1. Simply copy the code below and paste it in your Arduino IDE. Compile and Upload the code to the board just like from the previous example.

```C
/*
* Simple HTTP get webclient test
*/
#include <ESP8266WiFi.h>
const char* ssid = "__ENTER_YOUR_WIFI_SSID_HERE__";
const char* password = "__ENTER_YOUR_WIFI_ACCESS_PASSWORD_HERE__";
const char* host = "www.example.com";

void setup() {
  Serial.begin(115200);
  delay(100);
  // We start by connecting to a WiFi network
  Serial.println();
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);
  
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

int value = 0;

void loop() {
  delay(5000);
  ++value;
  Serial.print("connecting to ");
  Serial.println(host);

  // Use WiFiClient class to create TCP connections
  WiFiClient client;
  const int httpPort = 80;
  if (!client.connect(host, httpPort)) {
  Serial.println("connection failed");
  return;
  }

  // We now create a URI for the request
  String url = "/index.html";
  Serial.print("Requesting URL: ");
  Serial.println(url);

  // This will send the request to the server
  client.print(String("GET ") + url + " HTTP/1.1\r\n" +
  "Host: " + host + "\r\n" +
  "Connection: close\r\n\r\n");
  delay(500);

  // Read all the lines of the reply from server and print them to Serial
  while (client.available()) {
  String line = client.readStringUntil('\r');
  Serial.print(line);
  }
  
  Serial.println();
  Serial.println("closing connection");
}
```
2. Before you Compile and Upload the code provided above, change the WiFi access credentials of the following lines.
```C
#include <ESP8266WiFi.h>
const char* ssid = "__ENTER_YOUR_WIFI_SSID_HERE__";
const char* password = "__ENTER_YOUR_WIFI_ACCESS_PASSWORD_HERE__";
```
3. After setting up your WiFi name and password in the code, Compile and Upload the code to the board. Now open the Serial Monitor from the Arduino IDE by clicking the magnifying glass button at the upper right corner. 

![SerialMonitor](https://github.com/coolnumber9/aclc-ws/blob/master/images/SerialMonitor.png)

4. When you open the Serial Monitor set the baud to **115200**. You should see an output like the one below.

![ExtractHTMLFromWeb1](https://github.com/coolnumber9/aclc-ws/blob/master/images/ExtractingHtmlFromTheWeb1.png)
![ExtractHTMLFromWeb2](https://github.com/coolnumber9/aclc-ws/blob/master/images/ExtractingHtmlFromTheWeb2.png)

5. In our code, we query a request from the website **www.example.com** and display the text from the
website page **www.example.com/index.html**.

**Congratulations! Your ESP8266 WiFi Development board is connected to the internet. We are ready to make IoT projects!!!**