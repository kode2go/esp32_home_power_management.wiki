Welcome to the esp32_home_power_management wiki!

# Basic Setup

1. Purchase an ESP 32

2. Download Arduino IDE v2 from the website

3. Open Arduino IDE and go to File->Preferences and then under `Additional boards manager URL`: add:

```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

![image](https://user-images.githubusercontent.com/29664888/210182459-5fa8ae93-799c-4e8e-bee2-15d480c02daa.png)

4. That should update the libraries. Go to Tools->Board->Board Manager and search install esp32:

![image](https://user-images.githubusercontent.com/29664888/210182430-fee3ebd7-8801-4fb3-bf90-829509116f50.png)

5. Plug in your ESP32 into your machine via USB cable

6. Open up `Device Manager`, you will notice that the USB driver has an exclamation mark as its needs to be updated. Download the drivers from from :

https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads

And here:

https://github.com/kode2go/esp32_home_power_management/blob/main/CP210x_Universal_Windows_Driver.zip

The device manager will now show a new port you will use in the Arduino IDE

7. Restart the Arduino IDE

Now select for the ESP32 device its model is on Arduino IDE is DOIT ESP32 DEVKIT v1 - as written on the device itself.

Under Tools, choose the board and port:

![image](https://user-images.githubusercontent.com/29664888/210182665-2d4dadd3-17c8-4cc8-b71d-3a7a24ba153f.png)

8. Paste and upload the code to a new sketch found here under `main.ino`:

https://github.com/kode2go/esp32_home_power_management/tree/main/v1

9. The serial monitor should show the IP: `192.168.4.1` and the measurements

10. Connect your wifi to the `esp_32` webserver and then open a browser at the IP address

11. You will see the measurements:

![image](https://user-images.githubusercontent.com/29664888/210187031-92e8f86d-ad1a-41ea-b53d-19250674e20a.png)


# Code Explanation

## Simple code example

Here is an example of how you can set up an ESP32 access point web server that generates two random numbers every second and displays both values live in the browser using JavaScript to connect to the event stream and update the page with the new numbers every time an event is received:

```
#include <WiFi.h>
#include <WebServer.h>

const char* ssid = "esp32_ap";
const char* password = "password";

WebServer server(80);

void setup() {
  Serial.begin(115200);

  WiFi.mode(WIFI_AP);
  WiFi.softAP(ssid, password);

  server.on("/", []() {
    String html = "<html><head><script>";
    html += "var source = new EventSource(\"/random\");";
    html += "source.onmessage = function(event) {";
    html += "  var data = JSON.parse(event.data);";
    html += "  document.getElementById(\"output1\").innerHTML = data.num1;";
    html += "  document.getElementById(\"output2\").innerHTML = data.num2;";
    html += "};";
    html += "</script></head><body>";
    html += "<div id=\"output1\"></div>";
    html += "<div id=\"output2\"></div>";
    html += "</body></html>";

    server.send(200, "text/html", html);
  });

  server.on("/random", []() {
    static uint32_t counter = 0;

    String response = "id: ";
    response += counter++;
    response += "\n";
    response += "data: {\"num1\": ";
    response += random(0, 100);
    response += ", \"num2\": ";
    response += random(0, 100);
    response += "}\n\n";

    server.send(200, "text/event-stream", response);
  });

  server.begin();
  Serial.println("Web server started");
}

void loop() {
  server.handleClient();
}


```

This code creates an access point with the specified SSID and password and sets up a web server on port 80. It then defines two HTTP GET request handlers: one for the root URL ("/") that serves an HTML page with a script that uses the EventSource API to connect to the event stream at the "/random" URL, and another for the "/random" URL that generates two random numbers every second and sends them as an event stream response in the form of a JSON object.

The script in the HTML page parses the JSON object and updates the values of the two div elements with the new random numbers every time an event is received.

Keep in mind that this is just an example and you may need to modify the code to fit your specific needs. For example, you may want to change the frequency at which the random numbers are generated or add additional functionality to the HTML page.


# Circuit Overview

![image](https://user-images.githubusercontent.com/29664888/210187061-9173e811-46f7-407e-8aa0-9fad4b296922.png)

Components used:

- 2x 50k ohm resistors were used.
- 1x 10uF capapcitor
- 1x SCT-013-030 (https://innovatorsguru.com/sct-013-000/)
- 3.5mm female jack
- wire
- bread board

![image](https://user-images.githubusercontent.com/29664888/210187133-ca107e72-9166-4d84-8390-c802aa258b18.png)

- White wire goes to pin 34 and 3.5mm jack wire
- Blue wire goes to 3.5mm jack wire

# Site References

Main reference for setup and code:

https://savjee.be/blog/Home-Energy-Monitor-ESP32-CT-Sensor-Emonlib/

Second reference for setup and code:

https://harivemula.com/2022/03/19/home-energy-monitoring-using-esp32/

# Emonlib

Theory:

https://learn.openenergymonitor.org/electricity-monitoring/ct-sensors/interface-with-arduino

Circuit and code:

https://learn.openenergymonitor.org/electricity-monitoring/ctac/how-to-build-an-arduino-energy-monitor

Calibration:

https://learn.openenergymonitor.org/electricity-monitoring/ctac/calibration
