Parts list

- Main components
  - Mecanum wheel robot kit: https://www.amazon.com/gp/product/B07PRW11VR or https://www.aliexpress.com/item/4000122261137.html
    - Spare motors: https://www.aliexpress.com/item/4000149449495.html
  - Mini-PC w/ Intel i7-8650u, Wifi+Bluetooth card, no RAM or SSD: https://www.aliexpress.com/item/33022648537.html
    - 240GB mSATA SSD: https://www.amazon.com/gp/product/B0754KCV6X
    - 16GB DDR4 SODIMM RAM: https://www.amazon.com/gp/product/B074Q1P62K
- Power
  - 4000mAh 3S battery: https://hobbyking.com/en_us/turnigy-battery-heavy-duty-4000mah-3s-60c-lipo-pack-xt-90.html
  - 120V AC to 24V DC power supply: https://www.amazon.com/dp/B0146IAXYO/
  - 12V 3A inductive wireless charging module: https://www.amazon.com/gp/product/B07VZZR4ZK/
  - 8-20V to 12V 4A buck boost regulator (for powering the PC): https://www.aliexpress.com/item/32247327382.html
  - 12V 12A choke and capacitor passive noise filter for cars (filters 12V regulator output): https://www.amazon.com/dp/B000CEDZBA
  - 8.5V-48V to 10-50V 8A boost converter (takes 12V from wireless power receiver to like 13V for the BMS): https://www.aliexpress.com/item/32790779943.html
  - 3S Li-Po BMS module: https://www.aliexpress.com/item/32961705432.html
  - APM power module with 5.3V BEC for monitoring battery current and voltage: https://www.aliexpress.com/item/32776323415.html
  - XT-60 connectors: https://www.amazon.com/dp/B01ETROGP4/
  - (maybe) Arduino Nano: https://store.arduino.cc/usa/arduino-nano
- Sensors
  - VL53L0X laser range finders: https://www.aliexpress.com/item/32853594094.html
  - Intel RealSense T265 tracking camera: https://www.intelrealsense.com/tracking-camera-t265/
- Motor Controller v1
  - [PCB from commit 1c59f963](https://gitlab.cs.wallawalla.edu/robotics-club/Rover/tree/1c59f9639ea368679bd8b32e6799ca80e27606ea)
  - Teensy 3.2: https://www.pjrc.com/store/teensy32.html
  - TB6612 motor drivers: https://www.aliexpress.com/item/32903346167.html
  - Male and female 2.54mm (0.1in) pitch header pins
- Motor Controller v2
  - PCB from latest commits
  - Teensy 4.0: https://www.pjrc.com/store/teensy40.html
  - 10x 12.5mm pogo pins (for connecting to pads under the Teensy): https://www.aliexpress.com/item/33044114576.html
  - 2x TB6612FNG: https://www.mouser.com/ProductDetail/757-TB6612FNGC8EL
  - 2x TXS0108EPWR: https://www.mouser.com/ProductDetail/595-TXS0108EPWR
  - 2x 25V 10uF 1206 ceramic capacitors: https://www.mouser.com/ProductDetail/963-TMK316BJ106KL-T
  - 8x 25V 0.1uF 1206 ceramic capacitors: https://www.mouser.com/ProductDetail/80-C1206C104K3R
  - 2x 47kohm 0805 resistors
  - Male and female 2.54mm (0.1in) pitch header pins


Other parts we have (incomplete):

* Omni wheels: https://www.robotshop.com/en/100mm-omnidirectional-wheel-brass-bearing-rollers.html
* https://www.pjrc.com/store/teensylc.html
* https://store.arduino.cc/usa/arduino-uno-rev3
* L298n motor drivers https://howtomechatronics.com/tutorials/arduino/arduino-dc-motor-control-tutorial-l298n-pwm-h-bridge/
* BTS7960B motor drivers https://www.aliexpress.com/item/32647125360.html
* 3S BMS module: https://www.aliexpress.com/item/1000005493981.html