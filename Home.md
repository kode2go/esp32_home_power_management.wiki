Welcome to the esp32_home_power_management wiki!

For the ESP32 device its model is on Arduino IDE is DOIT ESP32 DEVKIT v1 - as written on the device itself.

Code for version 1 can be found here:

https://github.com/kode2go/esp32_home_power_management/tree/main/v1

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





