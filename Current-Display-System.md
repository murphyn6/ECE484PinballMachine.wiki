The display capabilities for this machine come from a single Adafruit 2050 TFTLCD display, the screen has touch capabilities for future iterations. The screen is driven by an HX8375D mobile display driver. Newer models of the display utilize an IL9341 chip. 
The screen can be found here: https://www.adafruit.com/product/2050

***
Driving the display is an Arduino Uno, the board communicates to the screen using SPI communication. 
Pin assignments to for the screen are:
* Vin to Arduino 5v
* GND to Ground
* CLK to Arduino 13
* MISO to Arduino 12
* MOSI to Arduino 11
* CS to Arduino 10
* C/D to Arduino 9
* RST to Arduino 8
CS, CD and RST are "flexible" meaning they can be assigned to any digital pin not in use. These need to be changed in the software as well. 
