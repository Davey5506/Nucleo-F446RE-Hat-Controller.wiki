The Hat Controller library contains controls for various alternate functions that are supported by the Nucleo-F446RE. This page contains the function prototypes and usage for each function.

## Functions
### `void init_usart(const uint32_t baudrate);`<br>
Initializes USART2 and sets it to transmit at a given baud rate.<br>
**Parameters: baudrate** -- Transmit rate of the USART in symbols per second.<br><br>

### `void send_char(const char c);`<br>
Transmits a single character from USART 2.<br>
**Parameters: c** -- Character to be transmitted from USART 2.<br><br>

### `void send_string(const char* str);`<br>
Transmits a string through USART2.<br>
**Paramters: str** -- Null terminated string to be output by USART2.<br><br>

### `void init_ultrasound(void);`<br>
Activates and configures dedicated pins for use with a HC-SR04 ultrasonic sensor.<br><br>

### `void init_servo(SERVO_t* servo);`<br>
Activates and configures dedicated pins for use with either a continuous or positional motion servo.<br>
**Parameters: servo** -- Structure containing the GPIO port and pin numbers of an attached servo motor.<br><br>

### `void init_adc(ADC_TypeDef* ADCx, uint8_t channel);`<br>
Activates and configures an ADC of the users choice.<br>
**Parameters:**
* **ADCx** -- Address of the ADC being activated.
* **channel** -- The channel of the ADC to be monitored.<br><br>

### `void adc_swtstart(ADC_TypeDef* ADCx);`<br>
Starts one time measurement of target analog input.<br>
**Parameters: ADCx** -- Address of the ADC measuring the analog input.<br><br>

### `void init_adc_interrupt(ADC_TypeDef* ADCx, uint8_t priority);`<br>
Sets desired ADC to trigger an interrupt when it finishes measuring an analog input.
**Parameters:**<br>
* **ADCx** -- ADC that will trigger the interrupt.
* **priority** -- Priority that the interrupt will take.<br><br>

### `uint16_t read_adc(ADC_TypeDef* ADCx);`<br>
Gets the voltage level measured from an ADC.<br>
**Parameters: ADCx** -- Address of the ADC that the measurement is coming from.<br>
**Returns:** An unsigned integer between 0 and 4095, to represent a voltage between 0V and 3.3V.<br><br>

## Type Definitions
### `typedef struct ULTRA_SOUND_t`<br>
Structure holding GPIO port addresses and pin numbers of the Ultrasonic Sensor header.<br>
**Members**<br>
`GPIO_TypeDef* TRIG_PORT`<br>
>Address of the GPIO port that is connected to the trigger pin.<br>

`uint8_t TRIG_PIN`<br>
>Pin number of the trigger pin.<br>

`GPIO_TypeDef* ECHO_PORT`<br>
>Address of the GPIO port that is connected to the echo pin.<br>

`uint8_t ECHO_PIN`<br>
>Pin number of the echo pin.<br><br>

### `typedef struct SERVO_t`<br>
Structure holding the GPIO port address and pin numbers for a servo.<br>
`GPIO_TypeDef* SERVO_PIN_PORT`<br>
>Address of the GPIO port that the servo pins are connected too.<br>

`uint8_t SERVO_PWM_PIN`<br>
>Pin number of the servo signal pin.<br>

`uint8_t SERVO_FEEDBACK_PIN`<br>
>Pin number of the servo feedback pin.<br>