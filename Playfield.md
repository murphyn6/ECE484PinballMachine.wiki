![image2 (76)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/a1abd32c-9fa2-4e49-b70f-3695edc88aff)

# Welcome to the playfield aspect of our 484 final pinball machine project. Get ready to hit some balls, get some bases, and win at a game at Wrigley Field! 

Within the scope of the project involving a baseball centric game and system design for a pinball machine, my solo aspect is the design, development, and integration of an interactive playfield. Please reference https://github.com/Frederick-Levins/ECE484SoloPB-PF/wiki for individual wiki and repo for playfield. As described below:

# Design

* Integrated IC taped under the board that uses resistors (1k), wiring, Arduino uno microcontroller, 4 servos, and 4 photoresistors
* Uses the change in light intensity to detect a ball has landed in a scoring position
* Code powers servos to move positions and hit ball back into play
* The LCD then updates scoring based on rules of baseball
* Set up follows ideology of baseball with a single, double, triple, and homerun.
* 4 3D printed cm by cm blocks are placed in front of each scoring position to allow for the ball to stay in place and be an achievable landing spot

The set up allows for a clean, interesting, and fun way to have a baseball themed field. It completely works and successfully makes for an interesting time playing. The following videos and images further explain and describe the playfield.

## Videos and Images of playfield

Homerun in right field. This is the base position where nothing has been detected and the photoresistor is reading light at a constant value. You can see the servo is at a base home position. It is waiting for a ball to land.

![image10 (4)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/037b90dc-d4d5-4306-a1c3-7fcb3014f0be)

Homerun in right field. This is the scoring position and is symbolic of a ball has landed and now been pushed back out. The score would update on the LCD and the ball would be coming back to the bumpers to be hit again. This means the photoresistor read a change in light intensity, seeing dark because of the ball blocking the hole. This represents a homerun and score increase.

![image9 (2)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/ce48c1e0-4a80-4180-8a87-f3198f4629f6)


Triple at third base. This is the base position where nothing has been detected and the photoresistor is reading light at a constant value. You can see the servo is at a base home position. It is waiting for a ball to land.

![image12 (2)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/b60d2817-b771-47fa-a705-c208338f6cd9)

Triple at third base. This is the scoring position and is symbolic of a ball has landed and now been pushed back out. The score would update the counter and trigger the LCD if proper and the ball would be coming back to the bumpers to be hit again. This means the photoresistor read a change in light intensity, seeing dark because of the ball blocking the hole. This represents a triple so the counter would update if a base had already been achieved before or a "player would be in scoring position".

![image11 (5)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/1efd0255-4e05-4dcb-b54d-8a06ea4c3f7c)

Double at second base. This is the base position where nothing has been detected and the photoresistor is reading light at a constant value. You can see the servo is at a base home position. It is waiting for a ball to land.

![image13 (2)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/b53342ef-c93b-4610-ac53-a35a9b8ac6a7)

Double at second base. This is the scoring position and is symbolic of a ball has landed and now been pushed back out. This means the photoresistor read a change in light intensity, seeing dark because of the ball blocking the hole. The score would update the counter and trigger the LCD if proper and the ball would be coming back to the bumpers to be hit again. This represents a double so the counter would update if a double or triple had already been achieved before or a "player would be in scoring position".

![image14 (3)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/91d0b25b-7a40-4d13-96e4-6ba6c5c10dc0)

Single at first base. This is the base position where nothing has been detected and the photoresistor is reading light at a constant value. You can see the servo is at a base home position. It is waiting for a ball to land.

![image16 (1)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/c36d8436-482a-46d8-a1f0-fae24e68ee7d)

Single at first base. This is the scoring position and is symbolic of a ball has landed and now been pushed back out. This means the photoresistor read a change in light intensity, seeing dark because of the ball blocking the hole. The score would update the counter and trigger the LCD if proper and the ball would be coming back to the bumpers to be hit again. This represents a single so the counter would update if a triple had already been achieved before or a "player would be in scoring position".

![image15 (3)](https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/a311f714-9739-492b-a075-f2e58b85d2b8)



This video shows the way the playfield would move theoretically if a player was hitting the ball into each hole of scoring positions. The photoresistor reads the light intensity change, powers the servos, knocks the ball out, and the play continues. Notice the issue with the servo at position two, this was not an issue during the original demo. It became an issue after the fact because the board had been moved leading to slight obstruction from the inside of the cardboard. This can easily be fixed by moving the servo to not hit the center area of the inside of the board. 

https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/d20e2858-407c-4480-bf27-82666a330e4f

This video further shows the simple issue at hand in the video above. This is a simple fix and not detrimental to play. 

https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/8e28569d-11ab-40df-b46f-0756ea456be0

Another angle of the servo and photoresistor functionality for clearer view.

https://github.com/murphyn6/ECE484PinballMachine/assets/82481374/7edf907a-d642-4c24-b80a-11e517cf8366



