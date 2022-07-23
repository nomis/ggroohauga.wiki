A PCB is required to connect the amplifier/console DE-15 to the microcontroller.

## Requirements
* Stackable through-hole socket for pin headers on the [S2 mini](https://www.wemos.cc/en/latest/s2/s2_mini.html) that can be fitted **either way up** (the [[Volume control knob]] will be connected to the pin headers on the other side of this)
* DE-15 connector for the console and amplifier that will not conflict with the USB connector in either direction
* Power the microcontroller from USB (the amplifier does not supply enough power)
* Share ground (pin 6) with the microcontroller and both DE-15 shields
* Connect pins 8, 12, 13, 15 via the microcontroller and pass-through the rest (excluding pin 11)
* Transistor to allow power to the console (pin 11) to be switched by the microcontroller
  * Support 3.3V power being supplied by the amplifier or the microcontroller

## Nice to have
* Aux input (must be possible to pass-through if the connector for this is not populated)
* Headphone output (must be possible to pass-through if the connector for this is not populated)
