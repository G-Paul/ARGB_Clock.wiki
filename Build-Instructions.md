# Parts List

### 3D printed parts: 
3D printed parts from [Printables](https://www.printables.com/model/937971-7-segment-rgb-led-clock-using-neopixels) (follow the print instructions in the Printables page on)

### ESP-32: 
ESP-32 will be the main microcontroller. Any variant should work (as long as it fits), however I recommend the [Waveshare ESP32 S3 mini](https://www.waveshare.com/esp32-s3-zero.htm) or the [SeedStudio XIAO ESP32S3](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html) for their compact size and USB-C port. I used the Waveshare one for my build. 


> **Note: I am using the _ESP32 v2.0.17_ Arduino SDK with and FastLED v3.7.0 in this project. For some reason, the ESP32 v3.0 and FastLED does not work with the ESP32 S3 boards (possibly due to the entirely software SPI interfaces). 
> Select the versions from the Board manager and Library Manager of Arduino IDE**

### WS2812b LED Strips (60 LEDS/metre):
The WS2812b LEDs are individually addressable RGB leds, meaning that the color of each led in an array (strip) can be individually controller.
The clock has 2 LEDs in each segment, and the spacing is ideal for 2 LEDs cut from a strip of 60 LEDs/metre. 
A 1 meter strip of 60LEDs/meter WS2812b strip is enough for this project. 

### APDS 9930 Ambient Light and Proximity Sensor: 
We just use the Ambient Light Sensor of the APDS 9930 in order to adjust the brightness of the leds. It can be replaced with any other I2C based ambient light sensor, just replace the respective functions in the code. It can also be entirely omitted and a fixed brightness can be used. 
> I do not recommend using a analog light sensor with this, and the ADCs of the ESP-32 are generally noisy


### Other components: 
- A touch switch (TTP223 or similar). (not used yet; in future scope)
- M3 Screws: 10mm and 25mm 
- Solid Core copper wires (I used ones from an Ethernet cable)
- Flexible wires for connecting the components together
- USB-C cable for powering the clock
