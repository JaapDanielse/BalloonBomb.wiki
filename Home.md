# Balloon Bomb
![BaloonBombS](https://github.com/user-attachments/assets/1338bd38-ee01-40ba-854b-d32ad8701a5a)<br>
Balloon Bomb is a fun project that will blow you away. It is inspired by and based on the popular online game "Keep talking and Nobody Explodes" but with a physical bomb you can build yourself.<br>
The bomb uses a balloon as it's “explosive” which is popped/punctured by a pin when time has expired or too many mistakes have been made.<br>
To disarm the bomb it must be connected to a PC on which the "Timed Explosive Device Analyzer" runs.<br>
This actually is another project of mine called "VirtualPanel" which provides a user interface for the Arduino running on Windows.

The bomb must be defused through teamwork.<br>
One or two of the participants work on the TEDA, on the PC and the bomb and the other team members, at a distance, reading the defusion manual.<br>
The game is about communicating efficiently. The bomb defusers indicate which module is to be played, and the participants with the manual then look up what to do and communicate this to the defusers.<br>
The timer starts as soon as the bomb is connected to the TEDA the counter is set to a time depending on the complexity of the bomb.<br> 

I used some of the ideas from "keep talking" but took care not to violate copyright.

The Bomb Defusion Manual is included in the release package in English and Dutch.<br>
For reference, the English version:
[Bomb Defusal Manual_V2.16.pdf](https://github.com/user-attachments/files/18468651/Bomb.Defusal.Manual_V2.16.pdf)

## Construction
Building this project is quite free format.<br>
The idea is to create something that looks like a time-bomb but how exactly is up to you.<br>
The basis of the bomb is a plastic trash bin of about 9 or 10 liters.<br>
The exact make or size is not important as long a balloon blown up inside presses against the sides.<br>
I just used an old bin I had sitting idly somewhere.<br>
Next we need to add some items to the outside of the bin: an Arduino UNO (with prototype PCB board and components) a servo, connector box, batteries, wires, stickers and voila you have created a bomb.<br>
The look with open electronics, battery cases and connector box was exactly the makeshift time bomb look I was looking for.<br>
Under "Materials list" you can find which components I used and under Build how I have constructed my bomb. 
But don't be afraid to go with components you already have. You will have a more fun and unique result.<br>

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
* Trash Bin about 9 liter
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
* Arduino power plug 5.5 x 2.1mm 

## Build
This is how I built my Balloon Bomb:

### Trash Bin
The kitchen trash bin I used is between 9 an 10 liters. When blown up inside a balloon pushes against the sides.
I used the top to make it look more like a bomb, but that is only cosmetic.
You can use it as-is or tinker something like I did. I made my top as open as possible to have the loudest "BANG".

<img src="https://github.com/user-attachments/assets/0ac3fa6d-4a9a-4ded-9e8f-46cc96b557b9" height="250"> 
<img src="https://github.com/user-attachments/assets/b2ec9908-c405-478e-a09d-cffb7eeeae65" height="250"> 

### Arduino Uno R3
The Arduino Uno is a prominent object on the Bomb. With flickering led's visible through the shield.<br>
I also used this because of its low price, robust and working on 5V.<br>
Making it easy to drive the servo and the buzzer.<br>
I attached the Arduino with standoffs and used truss screws on the inside of the bin covered with tape to avoid puncturing the balloon. <br>

### Display
I chose a TM1650 LED display because it looks like it belongs on a bomb.<br>
There are different versions, I had the one with a decimal point although I don't use this. 
One with a colon for clock display might also work.<br>
The display is controlled via I2C and so uses pins A4 (SDA) and A5 (SCL)<br>

<img src="https://github.com/user-attachments/assets/3da1e1e1-3ba1-452c-bd96-915c41239327" width="250">    
<img src="https://github.com/user-attachments/assets/34a083bc-40b6-4369-ab34-0a8a47801fb9" width="250">

There are several TM1650 modules available. Mine came with holes on the edges so I could use standoffs to fit it to the PCB.<br>
But using some other fitting (tie-wrap, double adhesive, hot glue) will do the job too.<br>
Unfortunately I didn't have the connector that was used so I soldered extra wires on the print and used those.<br>

### Buzzer
<img src="https://github.com/user-attachments/assets/7e459dda-5ac0-478f-9383-741f0ea9edcd" width="250"><br>
A standard passive piezo buzzer.<br>

### Button
<img src="https://github.com/user-attachments/assets/aee3913e-cf6e-4e52-89ed-8a5a06d3eea4" width="250"><br>
A standard pcb mountable push button. This one is blue but for the project you need a green one.<br>
If you can't get a green one you need to adapt the defusion manual to the color you have used.<br>

### Shield
The shield pcb is a prototype shield I ordered from AliExpress.<br>
<img src="https://github.com/user-attachments/assets/db64f348-ec48-4f71-9f89-74e9d15bb052" width="250"> 
<img src="https://github.com/user-attachments/assets/c68ac91a-ca88-4871-bef3-70d573e7516e" width="250"><br>
You probably need to use your own pin headers to connect it to the Arduino board.<br>
Next to the pin headers there is a row of soldering islands making it easy to connect leads.<br>

First the schematics:
![BalloonBomb Schematics](https://github.com/user-attachments/assets/38f7b4e5-e4bb-4c72-a54b-2344a252babe)

As you see I added an optional Servo Power control. See description below.
As indicated by optional, it is not necessary but it avoids the bomb exploding on startup unintentionally.

![Shield Standard](https://github.com/user-attachments/assets/d4e93827-6c9f-4b4c-9805-e9173a786f92)<br>

<img src="https://github.com/user-attachments/assets/d96ddda2-30a7-479e-95d8-fbe217622741" width="250"><br>

### Servo
A standard cheap 9g servo. When a pin is attached to the horn it acts as the bomb's detonator by puncturing the balloon. 
![Servo-SG90](https://github.com/user-attachments/assets/38cfee38-16f0-4cda-a2c9-e291db387020)
<img src="https://github.com/user-attachments/assets/a8cce5e8-577f-4ce9-a77e-46e89d3abc4d" width="250"><br>
Be aware that some pins are made of steel and therefore quite brittle. 
I found some pins made of iron which could easily be bent through the servo horn.<br>
Of course a hole in the bin is needed to allow the pin to reach the balloon.<br>

The servo control in rest is at 0 degrees and to detonate 30 degrees.<br>
It may require some adjustment of the servo parameters to adjust for your implementation.
You can find the servo values in Device.ino in the function Detonate().
```
  const int ServoRest = 0;
  const int ServoSting = 30;
```

### Connector Box
A simple plastic box to mount the banana-plug sockets into. 
I had this one (sold on Aliexpress) lying around, but any sturdy plastic box of about 10 x 6 x 3 cm. will do.<br> 

<img src="https://github.com/user-attachments/assets/c002801e-5ffa-4703-9b4d-671aabbb837e" height="250"><br>

Inside the wires connected to the banana plugs are soldered together and connected to ground while the sockets are connected to D2 (yellow), D3(green), D4(blue), D5(red) and D6(black). The color assignment is important to comply with the puzzle description in the "Bomb defusal manual".
See schematic.
The box is attached to the backside of the bomb using double adhesive tape. I made a custom cable out of separate wires held together with shrink tube and attached to the bomb with zip-ties. It connects to the shield using a pin header as connector.

### Battery holder
The bomb runs stand-alone powered by 4 AA penlights. I used 2 x 2 battery because that is what I had.
If you have a four battery holder that is fine as well of course. 
The Battery holder connects to the Arduino via a standard power plug (5.5 x 2.1mm).

### Serial Number
<img src="https://github.com/user-attachments/assets/74422561-090e-49dd-9931-fb0963f2e291" width="250"><br>
The serial number is needed as input for some of the puzzles. To comply with the puzzle descriptions in the "Bomb defusal manual" it must be an odd number. You can make up the rest yourself.

## Optional Servo Power Control
Initially I connected the (detonator) servo directly to VIN and GND. This however caused the servo to shudder during power up.
This, now and again, caused the balloon to pop.<br>
It's fairly easy to avoid this problem by powering up first and blowing up the balloon later.<br>
But I didn't like it and I had some 2N7000 FET's lying around.<br>
The 2N7000 is an N-channel MOSFET and can be used as a switch in the ground lead.<br>
I put one in the ground connection to the Servo and connected the D10 pin to the gate (G). 
Ground is connected to Source (S) and the servo's ground lead is connected to Drain (D) as shown in the diagram.<br>
In the software the Servo is now switched on just before detonation.<br>
The connections in the shield for this option are just a little bit different from the one without:<br>

![Shield Optional Servo Pwr Ctrl](https://github.com/user-attachments/assets/78458ee0-3328-4aae-b68b-ac1c2d743b47)<br>

## TM1650 Led display library
To control the TM1650 LED display you need to install a library for this.
Under library manager search for "TM1650" and select "install" on the TM1650 by Anatoli Arkhipenko. (thanks Anatoli!)<br>

![image](https://github.com/user-attachments/assets/3a86b995-3ecd-4cc1-8709-bb8232d1825d)

## VirtualPanel
Balloon Bomb uses VirtualPanel as "Timed Explosive Device Analyzer". Virtual Panel is another project of mine.<br>
It is a generic panel for experiments and prototyping and used here as interface for the bomb.<br>
You can download the software here https://github.com/JaapDanielse/VirtualPanel/releases (the latest one)<br>
And install it selecting:  "Sketch > Include library > Add Zip. Library" then select the downloaded zip.<br>

![image](https://github.com/user-attachments/assets/50c27550-3d2a-4d20-90f7-e9575c963dc6)<br>

After installation you can find the library in Documents\Arduino\libraries\VirtualPanel\ this folder contains a folder exe where you find the VirtualPanel.exe executable.<br>
When you run this it will start searching for an Arduino board which uses VirtualPanel<br>

Additional info on VirtualPanel: https://github.com/JaapDanielse/VirtualPanel/wiki

VirtualPanel allows you to configure a setup selecting pre-existing buttons and panels.<br>
In the bomb I used a different setup for each puzzle. This uses the VirtualPanel functionality to set up for another layout and reset to put it in effect.<br>
In the bomb sketch the PanelModx.ino files each define a setup for a specific layout.

## BalloonBomb Sketch
The Arduino Sketch consists of 11 .ino files. You will find these in the BalloonBomb release zip.
Just unzip on a convenient location and start the Arduino IDE from within the BalloonBomb Folder by double clicking on one of the ino files.
Then compile and upload.<br>
Dont forget to close IDE's serial monitor. It will block connecting VirtualPanel.

|Ino file|Description|
|:---------|:-----------------------|
|BalloonBomb.ino | Main sketch. Contains setup() and loop()|
|Device.ino | Hardware control. Display, Servo, Button, Beeper, Connector panel |
|Settings.ino | Handles data that is retained over time: Current Level, Set Counter value, Set modules |
|EepromSav.ino | Saves Settings data to Eeprom |
|Panel.ino | VirtualPanel generic code used over all PanelMod  |
|PanelNoMod.ino | VirtualPanel, Panel when no puzzle is shown |
|PanelModA.ino | VirtualPanel, Panel for puzzle A|
|PanelModB.ino | VirtualPanel, Panel for puzzle B|
|PanelModC.ino | VirtualPanel, Panel for puzzle C|
|PanelModD.ino | VirtualPanel, Panel for puzzle D|
|PanelModE.ino | VirtualPanel, Panel for puzzle E|

When compiling I got some unused parameter warnings. These originate in the Arduino core and can be ignored.

