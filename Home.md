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

11. You will see the measurements

# Code Explanation

# Circuit Overview:

 


