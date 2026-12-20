\# Session 5 - Timing samples using onboard timers instead of main loop



\## Hardware

&#x20;- Stm32 NUCLEO-G474RE

&#x20;- ARM Cortex-M4

&#x20;- Onboard STLINK-V3E debugger



\## Development Environment

&#x20;- STM32CubeIDE

&#x20;- STM32CubeMX

&#x20;- STM32CubeG4 HAL and BSP



\## Verified results

&#x20;- Made a 100 Hz simulated measurement scheduler using TIM6

&#x20;- Configured the timer to 170 MHz timer input, PSC 16999, ARR 99, 10 ms update period

&#x20;- Used TIM6 callbacks to increment a shared counter, the main would claim and process requests

&#x20;- Added functionality to handle normal and delayed batches

&#x20;- Processed latency

&#x20;- Occasional anomalous short callback intervals, will be investigated with multimeter

\## Future Work

&#x20;- I^2C

&#x20;- Real Sensors

&#x20;- Communicate with NAU7802



