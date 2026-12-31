
# 40c3PCBLEDC100R

![image](https://github.com/user-attachments/assets/d692fa62-913b-4617-aa82-82b4f41fff8f)

The 40c3PCBLEDC100 is a Coaster for your drinks with option for LED and microcontroller upgrade. By stacking the coasters, you can also build nice blinky towers.



## Rev.0

### Beginner-friendly Instructions with pictures
Try with LED1 first. If ok, then solder LED 2-8
1. [new LED Pinout! / abweichende Pinbelegung der LEDs! ](https://github.com/c3re/40c3PCBLEDC100R/blob/main/Rev.0/ws2812-pinout2026.jpg)
1. [pdf - work in Progress]  LED Pinout is different from this instructions, see above! (https://github.com/c3re/40c3PCBLEDC100R/blob/main/Rev.0/40c3pcb_anleitung_instruction.pdf)  Die Pinbelegung der neuen (40c3) LEDs ist anders als in dieser Anleitung. Bitte beachte (1.)

### Electrical connections

Important: Do not power the board by USB and an external power supply at the same time!
The Din pin of the first LED is connected to pin D4 (GPIO2) of the Wemos D1 mini. ...well, not directly: there is a MOS-FET Transistor in between to shift the signal level from 3.3V to 5V. 
Two of the mounting holes are connected to GND, two of the holes are connected to 5V. You can use this feature to stack multiple 40c3PCBLEDc100R Boards with brass spacers.

Beware!
New LED have different Pinout.

### Microcontroller
Type: "Wemos" D1 mini, ESP8266
#### Firmware
some Controllers are pre-flashed with WLED, some not.

we suggest WLED: 
* https://install.wled.me/
* https://kno.wled.ge/

you can also create your own firmware using Arduino or other platforms. Check out https://github.com/adafruit/Adafruit_NeoPixel

### proto-area
some ideas: microphone, buttons, potentiometer, LDR, DMX512, ...




### License
    
40c3PCBLEDC100R © 2026 by c3RE is licensed under CC BY 4.0. To view a copy of this license,   
visit http://creativecommons.org/licenses/by/4.0/


