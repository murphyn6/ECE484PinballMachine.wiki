The scoring system is driven by an Arduino Nano as a dedicated controller. This microcontroller has an ATmega328p and is compatible with the AVR toolchain.

![image](https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/c6d7757c-2b68-4d62-8639-4f57f1902aa4)
 

Scoring will be displayed with LED matrix displays, driven by a max7219 processor. 

![matrix](https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/c8317c48-4fed-4f73-9725-ff92638e11ae)

Home and away teams will be displayed using a 1602 LCD screen, using I2C communication to save pins for other use. 
![image](https://github.com/murphyn6/ECE484PinballMachine/assets/158515070/c6d2af69-46e4-49a6-83e4-ed8d3aefdb1c)
