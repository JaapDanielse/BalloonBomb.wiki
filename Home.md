# Balloon Bomb
![BaloonBombS](https://github.com/user-attachments/assets/1338bd38-ee01-40ba-854b-d32ad8701a5a)<br>
Balloon is a fun project that will blow you away. It is inspired by and based on the popular online game "Keep talking and Nobody Explodes" but with a physical bomb you can build yourself.<br>



## Material List
* Arduino Uno R3
* Arduino Uno Prototype PCB board
* Push Button
* Piezo buzzer
* TM1650 Display I2C module
* SG90 Micro Servo 9g
* 2 x 2 Slot AA Battery Case or 4 Slot AA Battery Case
* 5 x multi colored banana plug with sockets 
* Project Box approx. 100 x 60 x 30 mm.
* Kitchen Trash Bin about 10 liter
* Wires
* Tie-wraps
* Double adhesive tape
* Balloons
* A pin
* Pin headers
* Female pin headers
* 2N7000 FET (optional)
* Insulation Tape
* Shrink tube
* 4 Standoff's, nuts, screws


![BalloonBomb Schematics](https://github.com/user-attachments/assets/38f7b4e5-e4bb-4c72-a54b-2344a252babe)

![Shield Standard](https://github.com/user-attachments/assets/d4e93827-6c9f-4b4c-9805-e9173a786f92)<br>

## Optional Servo Power Control
Initially I built connected the (detonator) servo directly to VIN and GND. This however caused the servo to shudder during power up.
This caused the balloon, when present, to pop more often than not.<br>
Now is easy to avoid this problem by powering up first and blowing up the balloon later.<br>
But I didn't like it and I had some 2N7000 FET's lying around.<br>
The 2N7000 is an N-channel MOSFET and can be used as a switch in the ground lead.<br>
I put one in the ground connection to the Servo and connected the D10 pin to the gate (G). 
Ground is connected to Source (S) and the servo's ground lead is connected to Drain (D) as shown in the diagram.<br>
In the software the Servo is now switched on just before detonation.<br>
The connections in the shield for this option are just a little bit different from the one without:<br>
![Shield Optional Servo Pwr Ctrl](https://github.com/user-attachments/assets/78458ee0-3328-4aae-b68b-ac1c2d743b47)<br>


