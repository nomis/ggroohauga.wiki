A PCB is required to connect the amplifier/console DE-15 to the microcontroller.

## Requirements
* Stackable through-hole socket for pin headers on the [S2 mini](https://www.wemos.cc/en/latest/s2/s2_mini.html) that can be fitted **either way up** (the [[Volume control knob]] will be connected to the pin headers on the other side of this)
* DE-15 connector for the console and amplifier that will not conflict with the USB connector in either direction
* PCB around the DE-15 connector for the amplifier must be shaped to allow it to fit into the back of the amplifier directly without an extension cable
* For test purposes it must be possible to connect more than one PCB in series without an intermediate cable
* Power the microcontroller from USB (the amplifier does not supply enough power)
* Share ground (DE-15 pin 6) with the microcontroller and DE-15 shields
* Connect console DE-15 pins 8, 12, 13, 15 to the microcontroller pins 21, 38, 39, 37
* Connect amplifier DE-15 pins 8, 12, 13, 15 to the microcontroller pins 16, 17, 18, 40
* Pass-through DE-15 pins 1, 2, 3, 4, 5, 6 (most of these carry audio)
* No connection to DE-15 pins 7, 9, 10, 11, 14
* Connect microcontroller 3.3V power to the console (DE-15 pin 11) switched by microcontroller pin 15
* Connect amplifier 3.3V power (DE-15 pin 11) to microcontroller pin 14 for presence detection

## Nice to have
* Aux input (must be possible to pass-through if the connector for this is not populated)
* Headphone output (must be possible to pass-through if the connector for this is not populated)
