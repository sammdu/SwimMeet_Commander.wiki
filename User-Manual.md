## Electrical Circuit Schematic Diagram
![Schematic Diagram](https://raw.githubusercontent.com/sammdu/SwimMeet_Commander/master/Pictures/schematic.png)

## Printed Circuit Board Layout
The PCB has 2 copper layers.

#### Front/Top:
![PCB Front](https://raw.githubusercontent.com/sammdu/SwimMeet_Commander/master/Pictures/pcb3d_f.png)
#### Back/Bottom:
![PCB Back](https://raw.githubusercontent.com/sammdu/SwimMeet_Commander/master/Pictures/pcb3d_b.png)

## Macro Look-Up Table
*Note: For the MCP23017 IO expander, the GPIO-A memory pointer is `0x12`, GPIO-B memory pointer is `0x13`.*   
*Every input pin of the MCP23017 is pulled down to GND by a 10kOhm resistor, making them active-high.*   

| Functionality | Keyboard Shortcut | Physical Key | IC Pin | GPIO Group | I2C Reading |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Score Event | `Ctrl`+`S` | `SW7` | 7 | B | `0b10111111` |
| Get Times | `F3` | `SW6` | 6 | B | `0b11011111` |
| Previous Heat | `F4` | `SW5` | 5 | B | `0b11101111` |
| Next Heat | `F5` | `SW2` | 2 | B | `0b11111101` |
| Previous Event | `Ctrl`+`F4` | `SW3` | 3 | B | `0b11111011` |
| Next Event | `Ctrl`+`F5` | `SW4` | 4 | B | `0b11110111` |
| Up Arrow | `↑` | `SW11` | 26 | A | `0b11011111` |
| Down Arrow | `↓` | `SW12` | 27 | A | `0b10111111` |
| Left Arrow | `←` | `SW1` | 1 | B | `0b11111110` |
| Right Arrow | `→` | `SW10` | 25 | A | `0b11101111` |
| Accept Discrepancy | `←`, pause, `Enter` | `SW13` | 28 | A | `0b01111111` |
| Enter | `Enter` | `SW9` | 24 | A | `0b11110111` |
| Close Window | `Alt`+`F4` | `SW8` | 23 | A | `0b11111011` |
