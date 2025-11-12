The STM32F446RE microcontroller that the Nucleo-F446RE is built around contains over 14 timers that can be used for various functions. The Hat Controller library provides functions for setting up and configuring timers.

>[!WARNING]
>Timer 7 is used internally for controlling the seven segment display. Any attempt to use Timer 7 elsewhere in your code may cause unpredictable behavior.

## Functions
### `void init_sys_tick(uint32_t ticks);`
Setup the Systick timer and activate the Systick timer interrupt.<br>
**Parameter: ticks** -- The value that the Systick timer will count to before overflowing to 0.<br>
>[!NOTE]
>The Systick timer is set to run at the 16MHz HSI clock of the microcontroller.

>[!CAUTION]
>The auto reload register of the Systick timer is only 24 bits wide, therefore passing a 

### `void delay_us(uint32_t us);`
Stops program execution for a set period of time in micro seconds.<br>
**Parameters: us** -- Time in micro seconds that the program will pause.<br>
>[!CAUTION]
>This function relies on the Systick timer to time the delay. Call `init_sys_tick(uint32_t us);` before calling `delay(uint32_t us);`

### `void init_adv_timer(TIM_TypeDef* TIMx, uint32_t freq, uint32_t arr, bool cnt_enable, bool pwm_enable);`
Sets up and configures a target advanced timer.<br>
**Parameters:**
* **TIMx** -- Target time to be setup.
* **freq** -- Frequency that the timer will count at.
* **arr** -- Counter value that the timer will reset at.
* **cnt_enable** -- Sets whether or not the timer will start counting after configuration.
* **pwm_enable** -- Sets whether or not the timer will generate a PWM output.

### `void init_gp_timer(TIM_TypeDef* TIMx, uint32_t freq, uint32_t arr, uint8_t enable);`
Sets up and configures a target general timer.<br>
**Parameters:**
* **TIMx** -- Target time to be setup.
* **freq** -- Frequency that the timer will count at.
* **arr** -- Counter value that the timer will reset at.
* **enable** -- Sets whether or not the timer will start counting after configuration.

### `void init_timer_IRQ(TIM_TypeDef* TIMx, uint16_t priority);`
Activates interrupt of a target timer.<br>
**Parameters:**
* **TIMx** -- Target time to be setup.
* **priority** -- The precedence that the timer's interrupt will take over other interrupts.

## Macros
### `SYSTEM_FREQ`
Frequency of the HSI clock.<br>
**Value:** 16MHz<br>