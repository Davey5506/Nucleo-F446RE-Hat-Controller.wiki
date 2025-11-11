The hat that the Hat Controller library is intended to used with is equipped with a four digit seven segment display. This library is capable of interfacing with display to show four digit integers and floats.<br>
>[!CAUTION]
>The functions in this section of the library internally use timer 7 for multiplexing. Do not attempt to use timer 7 in other locations in the code as this could break the code driving the seven segment display.

## Functions
### `void init_ssd(uint16_t reload_time)`
Activates and configures timer 7 and GPIO pins that are connected to the SSD.<br>
**Parameters: reload_time** -- Amount of time spent displaying a single digit, with 0.1ms precision.<br>

### `display_num(uint16_t num, uint8_t decimal_place)`
Displays a number to the SSD.
**Parameters:**<br>
* **num** -- Number to be displayed to the SSD.
* **decimal_place** -- The position of the decimal point on the SSD.<br>