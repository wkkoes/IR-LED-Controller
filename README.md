# IR-Controlled RGB LED Driver – Custom STM32G0 PCB

Custom 2-layer printed circuit board designed in **KiCad 9.0** for an infrared-controlled RGB LED driver powered via USB-C, built around the **STM32G030F6Px** (ARM Cortex-M0+) microcontroller.

> **Project Status:** **Work in Progress (Rev 1.1 Rerouting & Firmware Phase)**  
> Complete schematic capture and component placement. Currently rerouting the USB-C power and CC1/CC2 nets after a 180° footprint orientation update on connector `J1`, prior to ordering the PCB and developing **Zephyr RTOS** firmware.

## 3D Hardware Preview
<img width="1308" height="1420" alt="image" src="https://github.com/user-attachments/assets/b34e6134-782b-4e87-9c42-1d301ae84085" />


## Schematic & Layout (Rev 1.1 in progress)
<img width="1856" height="1270" alt="image" src="https://github.com/user-attachments/assets/73495555-51fc-419b-b5bd-a624ac4c9f68" />
<img width="734" height="938" alt="image" src="https://github.com/user-attachments/assets/2954fd12-979f-422e-8702-8672d70ed1d1" />



## Hardware Specifications
* **MCU:** `STM32G030F6Px` (TSSOP-20) with hardware PWM outputs (`PA8`, `PA9`, `PA10`) and external interrupt input (`PA0`)
* **Power Stage:** 14-pin USB-C receptacle (`J1`) with `5.1 kΩ` CC1/CC2 pull-down resistors (`R1`, `R2`) for 5V sink negotiation and an `AMS1117-3.3` LDO regulator (`U1`) with `10 µF` / `100 nF` decoupling (`C1`–`C3`)
* **RGB Power Switching:** 3x low-side N-channel MOSFETs (`Q1`–`Q3`) with `100 Ω` gate resistors (`R3`–`R5`) driving a 4-pin 5V RGB LED strip header (`J3`)
* **IR Receiver:** `TSOP382xx` (`U3`) demodulator connected to `PA0` (`IR_DATA`)
* **Debug Interface:** 4-pin SWD header (`J2`: `+3.3V`, `SWDIO`, `SWCLK`, `GND`)
