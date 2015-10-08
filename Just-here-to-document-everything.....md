---
***
****
____
Many thanks to the team on Romraider for reverse engineering parameter addresses.
Thank you Obeisance on ClubWRX for writing the functions necessary to poll to and read from Subaru's SSM protocol. [Original Thread](http://www.clubwrx.net/forums/tutorials-diy/134423369-clock-pod-mod-subarb-select-monitor-ecu-polling-arduino.html)


## Arduino Shield
---
Interpreting the schematic posted by Obesiance:
Parts list include the following:
* proto board
* Enough headers
* LM339 IC
* 7pin socket(optional)
* (5) 10k Ohm resistors
* (1) 1k Ohm resistor
![](https://github.com/UEDan/SubaruSSMClockPodMod/blob/noRTC/shield/Schematic.jpg)

I was able to create the following shield from an off the shelf general proto-board.
##### Front (Unpopulated IC connector)
![](https://github.com/UEDan/SubaruSSMClockPodMod/blob/noRTC/shield/Front.JPG)
##### Back
![](https://github.com/UEDan/SubaruSSMClockPodMod/blob/noRTC/shield/Back.JPG)
##### Layout (pin 1 of IC is bottom left pin)
![](https://github.com/UEDan/SubaruSSMClockPodMod/blob/noRTC/shield/SSM%20Shield.png)