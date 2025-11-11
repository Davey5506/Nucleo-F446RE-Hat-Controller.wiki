The Nucleo-F446RE board has 50 exposed GPIO pins. The Hat Controller library contains several function to simplify the setup and use of these pins.<br>
## Functions
### `void init_gpio(GPIO_TypeDef* GPIOx);`<br>
Activates GPIO input GPIO port.<br>
**Paramters: GPIOx** -- GPIO port to activated.<br><br>

### `void init_pmod(PMOD_t pmod);`<br>
Activates GPIO ports connected to target PMOD connector.<br>
**Paramters: pmod** -- Structure containing pin numbers and GPIO ports connected to PMOD headers.<br><br>

### `void set_pin_mode(GPIO_TypeDef* GPIOx, uint8_t pin, PIN_MODE mode);`<br>
Sets operating mode of a target pin.<br>
**Parameters:**
* **GPIOx** -- GPIO port that the target pin is connected too.
* **pin** -- Index of the target pin.
* **mode** -- Operating mode of the target pin.<br><br>

### `void set_pin_pull(GPIO_TypeDef* GPIOx, uint8_t pin, PIN_PULL pull);`<br>
Sets the pull direction of a target pin.<br>
**Parameters:**<br>
* **GPIOx** -- GPIO port that the target pin is connected too.
* **pin** -- Index of the target pin.
* **pull** -- Pull direction of the target pin.<br>
>[!IMPORTANT]
>This function only works properly when the target pin is set to be an input.
<br>

### `void set_output_type(GPIO_TypeDef* GPIOx, uint8_t pin, PIN_OUTPUT_TYPE type);`<br>
Set the behavior of a target output pin.<br>
**Parameters:**<br>
* **GPIOx** -- GPIO port that the target pin is connected too.
* **pin** -- Index of the target pin.
* **type** -- Desired behavior of the target output pin.<br><br>

### `void write_pin(GPIO_TypeDef* GPIOx, uint8_t pin, PIN_VALUE value);`<br>
Write a bit to a target pin.<br>
**Parameters**
* **GPIOx** -- GPIO port that the target pin is connected too.
* **pin** -- Index of the target pin.
* **value** -- Bit value to be written to the target pin.<br><br>

### `PIN_VALUE_t read_pin(GPIO_TypeDef* GPIOx, uint8_t pin);`<br>
Read a bit from a target pin.<br>
**Parameters**
* **GPIOx** -- GPIO port that the target pin is connected too.
* **pin** -- Index of the target pin.<br>

**Returns:**
* **HIGH** -- Target pin holds a digital '1' as its value.
* **LOW** -- Target pin holds a digital '0' as its value.<br><br> 

### `void toggle_pin(GPIO_TypeDef* GPIOx, uint8_t pin);`<br>
Swaps the output value of a target pin to the opposite of its current state.<br>
**Paramters:**
* **GPIOx** -- GPIO port that the target pin is connected too.
* **pin** -- Index of the target pin.<br><br>

## Type Definitions
### `typedef struct PMOD_t`<br>
Stores the ports and pin numbers of the pins connected to a PMOD header.<br>
**Members**<br>
`GPIO_TypeDef* GPIO_PORTS[4]`<br>
>A list of the GPIO port that are connected to the PMOD header.<br>

`GPIO_TypeDef* PIN_PORTS[8]`<br>
>A list of connected GPIO ports mapped to `PIN_NUMS`.<br>

`uint8_t PIN_NUMS[8]`<br>
>A list of port specific pin numbers.<br>

>[!NOTE]
>There are predefined structures for each PMOD in gpio.c that are externally accessible to the user.

### `typedef enum PIN_VALUE_t`<br>
Represents the state of a GPIO pin.<br>
**Values**<br>
`High`<br>
>Represents a Binary '1'.<br>

`LOW`<br>
>Represents a Binary '0'.<br>

## Enumerations
### `enum PIN_MODE`
Represents the operating mode of a GPIO pin.<br>
**Values**<br>
`INPUT`<br>
`OUTPUT`<br>
`AF`<br>
`ANALOG`<br>

### `enum PIN_PULL`
Represent the direction of a GPIO pins pull resistor.<br>
**Values**<br>
`NO_PULL`<br>
`PULL_UP`<br>
`PULL_DOWN`<br>

### `enum PIN_OUTPUT_TYPE`
Represent the output behavior of a GPIO pin.<br>
**Values**<br>
`PUSH_PULL`<br>
`OPEN_DRAIN`<br>