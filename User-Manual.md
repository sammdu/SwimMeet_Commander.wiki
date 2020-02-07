### Macro Look-Up Table
*Note: For the MCP23017 IO expander, the GPIO-A memory pointer is `0x12`, GPIO-B memory pointer is `0x13`.*   
*Every input pin of the MCP23017 is pulled down to GND by a 10kOhm resistor, making them active-high.*   

| Functionality | Keyboard Shortcut | Physical Key | IC Pin | GPIO Group | I2C Reading |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Score Event | `Ctrl`+`S` | `SW7` |  | B | `0b10111111` |
| Get Times | `F3` | `SW6` |  | B | `0b11011111` |
| Previous Heat | `F4` | `SW5` |  | B | `0b11101111` |
| Next Heat | `F5` | `SW2` |  | B | `0b11111101` |
| Previous Event | `Ctrl`+`F4` | `SW3` |  | B | `0b11111011` |
| Next Event | `Ctrl`+`F5` | `SW4` |  | B | `0b11110111` |
| Up Arrow | `↑` | `SW11` |  | A | `0b11011111` |
| Down Arrow | `↓` | `SW12` |  | A | `0b10111111` |
| Left Arrow | `←` | `SW1` |  | B | `0b11111110` |
| Right Arrow | `→` | `SW10` |  | A | `0b11101111` |
| Accept Discrepancy | `←`, pause, `Enter` | `SW13` |  | A | `0b01111111` |
| Enter | `Enter` | `SW9` |  | A | `0b11110111` |
| Close Window | `Alt`+`F4` | `SW8` |  | A | `0b11111011` |
