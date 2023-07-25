To autotune the Proportional–Integral–Derivative extruder temperature controller use Marlin's [`M303`](https://marlinfw.org/docs/gcode/M303.html):
* To autotune with 10 cycles at an extruder temperature of 195°C with debugging messages enabled and print the result: `M303 C10 D S195`

Result (2023-07-25): `P19.64 I1.05 D91.70`

Related commands:
* View the current values: `M503`
* Set current PID settings: `M301 P19.64 I1.05 D91.70`
* Save current values to EEPROM: `M500`
* Load values stored in EEPROM: `M501`
* Load defaults: `M502`