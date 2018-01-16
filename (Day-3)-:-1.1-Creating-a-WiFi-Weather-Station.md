> Notes here are mostly borrowed from BitStoc Electronics content/materials which are also built on top of other tutorials. I rephrased statements, updated some content (screenshots and texts), and added overall improvements.

***
# Creating a WiFi Weather Station using Arduino + ESP8266 + DHT22
In this project, we will create a simple Weather Station over a WiFi connection. Temperature and Humidity are read from the sensor (DHT22) and then the readings can be viewed on a browser.

## HW Requirements
* ESP8266 WiFi Development Board
* DHT22 Temperature and Humidity Sensor
* USB A to micro B cable
* Breadboard
* Connecting Wires
* 10K Resistor

## Wiring Guide
Construct the circuit shown below. The 3.3V and GND pins of the ESP8266 WiFi Dev board is connected to the Power and GND rails of the breadboard. The first pin of the DHT22 is connected to Power 3.3V, pin 2 of DHT22 is connected to (GPIO2) **D4**, also in pin 2 is a 10k ohm resistor and the other end is connected to 3.3V, pin 3 is open and pin 4 is connected to Ground rail.

![WifiWeatherStation-Wiring](https://github.com/coolnumber9/aclc-ws/blob/master/images/WiringDiagram-WeatherStation.png)

## Add a Library
1. Download the DHT sensor library from this [link](https://drive.google.com/open?id=0B5RP5NsysFygZzE4bE9JZ04yUEk).
2. Extract the folder “**dht_tester**” from the zip file “**dht_tester.zip**”. Copy the “**dht_tester**” folder, go to the folder location of your Arduino libraries (**C:\Program Files (x86)\Arduino\libraries**) folder and paste the “**dht_tester**” folder there.

![dht-tester-folder](https://github.com/coolnumber9/aclc-ws/blob/master/images/dht-tester-lib-folder.png)

## Upload the Code
1. Create a new sketch.

```C
/*
  WiFi Weather Station with ESP8266 by BITSTOC Electronics
  Demo Code for ESP8266 WiFi Development Board
  July 2016  

  Based on DHTServer - ESP8266 Webserver with a DHT sensor as an input
  of Mark Barela  
  
  NOTE: Compile and Upload this demo code using Arduino IDE v1.6.5
*/

#include <ESP8266WiFi.h>
#include <WiFiClient.h>
#include <ESP8266WebServer.h>
#include <DHT.h>
#define DHTTYPE DHT22
#define DHTPIN 2

const char* ssid = "__ENTER_YOUR_WIFI_SSID_HERE__";
const char* password = "__ENTER_YOUR_WIFI_ACCESS_PASSWORD_HERE__";

ESP8266WebServer server(80);

// Initialize DHT sensor
// NOTE: For working with a faster than ATmega328p 16 MHz Arduino chip, like an ESP8266,
// you need to increase the threshold for cycle counts considered a 1 or 0.
// You can do this by passing a 3rd parameter for this threshold. It's a bit
// of fiddling to find the right value, but in general the faster the CPU the
// higher the value. The default for a 16mhz AVR is a value of 6. For an
// Arduino Due that runs at 84mhz a value of 30 works.
// This is for the ESP8266 processor on ESP-01
DHT dht(DHTPIN, DHTTYPE, 11); // 11 works fine for ESP8266

float humidity, temp_f; // Values read from sensor
String webString = ""; // String to display

// Generally, you should use "unsigned long" for variables that hold time
unsigned long previousMillis = 0; // will store last temp was read
const long interval = 2000; // interval at which to read sensor

void handle_root() {
  server.send(200, "text/plain", "Hello from the weather esp8266, read from /temp or /humidity");
  delay(100);
}

void setup(void)
{
  // You can open the Arduino IDE Serial Monitor window to see what the code is doing
  Serial.begin(115200); // Serial connection from ESP-01 via 3.3v console cable
  dht.begin(); // initialize temperature sensor
  // Connect to WiFi network
  WiFi.begin(ssid, password);
  Serial.print("\n\r \n\rWorking to connect");
  // Wait for connection
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("DHT Weather Reading Server");
  Serial.print("Connected to ");
  Serial.println(ssid);
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
  server.on("/", handle_root);
  server.on("/temp", []() { // if you add this subdirectory to your webserver call, you get text below :)
    gettemperature(); // read sensor
    webString = "Temperature: " + String((int)temp_f) + " F"; // Arduino has a hard time with float to string
    server.send(200, "text/plain", webString); // send to someones browser when asked
  });
  server.on("/humidity", []() { // if you add this subdirectory to your webserver call, you get text below :)
    gettemperature(); // read sensor
    webString = "Humidity: " + String((int)humidity) + "%";
    server.send(200, "text/plain", webString); // send to someones browser when asked
  });
  server.begin();
  Serial.println("HTTP server started");
}

void loop(void)
{
  server.handleClient();
}

void gettemperature() {
  // Wait at least 2 seconds seconds between measurements.
  // if the difference between the current time and last time you read
  // the sensor is bigger than the interval you set, read the sensor
  // Works better than delay for things happening elsewhere also
  unsigned long currentMillis = millis();
  if (currentMillis - previousMillis >= interval) {
    // save the last time you read the sensor
    previousMillis = currentMillis;
    // Reading temperature for humidity takes about 250 milliseconds!
    // Sensor readings may also be up to 2 seconds 'old' (it's a very slow sensor)
    humidity = dht.readHumidity(); // Read humidity (percent)
    temp_f = dht.readTemperature(true); // Read temperature as Fahrenheit
    // Check if any reads failed and exit early (to try again).
    if (isnan(humidity) || isnan(temp_f)) {
      Serial.println("Failed to read from DHT sensor!");
      return;
    }
  }
}
```
2. Before you Compile and Upload the code provided above, change the WiFi access credentials of the following lines.
```C
#include <ESP8266WiFi.h>
const char* ssid = "__ENTER_YOUR_WIFI_SSID_HERE__";
const char* password = "__ENTER_YOUR_WIFI_ACCESS_PASSWORD_HERE__";
```
3. After setting up your WiFi name and password in the code, Compile and Upload the code to the board. Now open the Serial Monitor from the Arduino IDE by clicking the magnifying glass button at the upper right corner. 

![done-uploading-code](https://github.com/coolnumber9/aclc-ws/blob/master/images/DoneUploadingWiFiWeatherStationSketch.png)

4. When you open the Serial Monitor set the baud to **115200**. Take note of the IP Address shown in your Serial monitor. For example: **192.168.1.5**. You should see an output like the one below.

![SerialMonitor](https://github.com/coolnumber9/aclc-ws/blob/master/images/SerialMonitor.png)

![weather-station-serial-monitor](https://github.com/coolnumber9/aclc-ws/blob/master/images/DHTWeatherReadingServer-SerialMonitor.png)

If you have **PUTTY**, you may also use it instead of the Serial Monitor provided built-in by the Arduino IDE.

![serial-putty](https://github.com/coolnumber9/aclc-ws/blob/master/images/Serial-Putty.png)

## What you should see
Now we are going to view the temperature and humidity. Using your computer or mobile phone connected to the same WiFi network with your board, open your favorite web browser and go to the IP Address shown in your Serial Monitor.

Once connected to the server, you will see this.

![ws-server-up](https://github.com/coolnumber9/aclc-ws/blob/master/images/ws-server-up.png)

In order to get the temperature and humidity to be displayed, type in the keyword **/temp** or **/humidity** after the **IP_Address**.

![ws-humidity](https://github.com/coolnumber9/aclc-ws/blob/master/images/ws-humidity.png)

![ws-temp](https://github.com/coolnumber9/aclc-ws/blob/master/images/ws-temp.png)

**That's it! Well done! Be sure to review the code to understand how the sensor reads the data and how the server displays the reading on the browser.**
