# Arduino code requirements
The Arduino is connected over USB to the Pi. The Arduino code should respond to any message over serial with a line containing, separated by commas:
1. The solar intensity (in kW/m^2)
1. The wind speed (In m/s, from the anemometer)
1. The load power (In watts, calculated from the current sensor)

Details on the wiring of the Arduino are in the electronics documentation. Code is the TICode.ino file. 