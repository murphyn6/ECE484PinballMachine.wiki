1. The display capabilities for this machine come from a single Adafruit 2050 TFTLCD display, the screen has touch capabilities for future iterations. The screen is driven by an HX8375D mobile display driver. Newer models of the display utilize an IL9341 chip. 
The screen can be found here: https://www.adafruit.com/product/2050
![IMG_2701](https://github.com/jbowens130/pinball-scoring/assets/158515070/9da90167-a4ab-4acc-a075-05b4f28569e8)

***

The screen can run in either 8-bit parallel or SPI mode, SPI mode is better for this project, as it requires half the amount of pins. To set this board up for SPI mode, you need to solder the IM2 jumper on the back of the board closed. OR you can tie the IM2 header pin to the 3Vo pin on the screen, **DO NOT TIE THE IM2 PIN TO 5 VOLTS**. The picture below shows the jumper that needs soldered closed. 
![IMG_2726](https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/313b7892-13ed-4530-931c-f89251337d6e)
If you are using the board in 8-bit parallel mode, you do not need to solder this jumper closed. 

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
The picture below shows the correct headers to use for SPI communication. 
![IMG_2727](https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/a8e3b05f-c36e-4a68-9f7c-91f52ddb8659)

***
**Libraries needed for screen functionality**
* Both of these libraries are available through the Arduino library manager within the IDE, or on github if using an external IDE
* Adafruit_HX8375D (SPI communication to screen)
* Adafruit_GFX (Basic graphics functionalities)
***
**Mounting**
* We cut a rectangle that was the size of the screen using a hobby knife, then press fit the screen into the machine. This gave a snug fit that held up during our play tests. 
![IMG_2699](https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/23321b52-8146-4f44-b8fb-2d0bff2de9a2)
*** 
**Communication with playfield**
* The board that ran the display received data from the board that controlled the playfield. In order to make this work with the least amount of interference, we decided to send a series of pins high or low. The board that controlled the display would read these pins to determine the state of the playfield. 
* This diagram shows the wiring between the two
* **DO NOT FORGET THE COMMON GROUND BETWEEN THE TWO BOARDS**
![image](https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/7e2faf0b-b2db-40bc-8299-52e3c04fb10f)
***
**Software Considerations** 
*Delays were a hang up for a while, the delays are crucial for a couple reasons. Mainly, the playfield Arduino has a habit of sending a state for longer than necessary. Delays on this end keep the display from becoming bogged down by constant transmission. You can tweak them to experiment, but the delays in the software are what we found to work best.
***
**Working Product** 

https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/dcc736a3-7a0b-40c6-be84-9d595095b5ee

