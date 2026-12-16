\# Session 3 - First STM32 Firmware without use HAL GPIO functions



\## Hardware

&#x20;- Stm32 NUCLEO-G474RE

&#x20;- ARM Cortex-M4

&#x20;- Onboard STLINK-V3E debugger



\## Development Environment

&#x20;- STM32CubeIDE

&#x20;- STM32CubeMX

&#x20;- STM32CubeG4 HAL and BSP



\## Verified results

&#x20;- Used GPIOA PC5 as ouput and GPIOC PC13 as input 

&#x20;- Enabled the peripheral clock for the ports that were needed

&#x20;- Used MODER to set the modes of PC5 and PC13

&#x20;- Used ODR to read the output of PC5

&#x20;- USED IDR to read the current state of PC13

&#x20;- Used BSRR to change the states of PC5

&#x20;- Enabled edge detection with a 30ms debounce checker

&#x20;- Changed registers using bitwise operations over HAL functions

&#x20;- Fixed mistake using = instead of |=, resetting other bits



\## Future Work

&#x20;- Understand polling vs hardware interrupts 

&#x20;- Configure PC13 as an external interrupt source

&#x20;- Learn NVIC interrupt handling and callbacks

&#x20;- Implement interrupt-driven button events

&#x20;- Use the ST-Link virtual COM port to send debugging messages straight to device

&#x20;- Combined button events with UART outputs to build a simple event logger



