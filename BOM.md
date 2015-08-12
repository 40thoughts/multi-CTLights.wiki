# BOM (Bill of materials)

**The parts in bold are the ones the team would have to work on.**

## Pads
### Hardware
+ **Printed parts**
+ **Arduino Pro Mini 3.3V**
+ HC-SR04+ 3.3V - **Ultrasonic Module**
+ SI4432 433M - **Wireless Transceiver Module**
+ TLC5940 - 16 channels **led driver** (**x2** for 10 RGB leds => _10leds * 3colors = 30channels_)<br>
Get more details about this chip by watching [this video](https://www.youtube.com/watch?v=FehBLNHMlfo) that dude explains it very well.
+ Power switch
+ (RGB) **Leds**
+ Resistors
+ Capacitors
+ **Battery 3.7V** (Capacity on demand)

### Software
+ **Arduino Code**
  + **RC interface**
  + **Leds management**
  + **Distance sensing** (~5<n<20cm)

## Controller
### Hardware
+ **Printed parts ?**
+ **Raspberry Pi**
+ **Battery** (Voltage/capacity on demand)
+ **Power supply**
+ Power switch
+ LCD Screen ?
+ TP4056 1A - **Lipo battery charging module**
+ SI4432 433M - **Wireless Transceiver Module**
+ WiFi module (Probably a USB adapter) or Ethernet

### Software
+ Processing ?/NodeJS ?
  + **Graphical interface**
  + **RC interface**
  + **Light modes**