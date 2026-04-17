# Electrical
## Overview
This section describes the general wiring of the Star-Track system, including the custom PCB and overall system connections.

### Recommended Improvements

It was decided to use DC motors with encoders to avoid missed ticks and reduce error accumulation during operation. We believe that using stepper motors with encoder feedback would provide better performance, offering higher precision and the ability to detect missed steps. This approach has been implemented at the hardware level, but it has not been tested. It is also not currently supported in the software.

---

## Wiring
The schematic below illustrates how all components are interconnected within the system.

<img width="715" height="531" alt="Electric shematic" src="https://github.com/user-attachments/assets/bbe38005-dc13-4c1f-becc-83f3e5592ab6" />


An emergency stop (E-stop) is included for safety, allowing immediate shutdown of the system when required.

### Power Supply

The system is designed to operate with a 12V power source. Any standard 12V battery should be sufficient to power the system. For the Raspberry Pi 5, a phone battery is used to power it.

---
## PCB

A custom PCB was designed to simplify wiring and ensure that all components can be connected using dedicated connectors.

<img width="827" height="445" alt="Capture d’écran 2026-03-29 084021" src="https://github.com/user-attachments/assets/a9c70805-6ff1-4fc4-be44-27810ad5cd13" />

<img width="828" height="452" alt="Capture d’écran 2026-03-29 084140" src="https://github.com/user-attachments/assets/4998cc6a-cb92-4d49-9818-71bd9fe6e231" />
All design files (schematics, PCB layout, and manufacturing files) are available in the repository under:  
`Arduino_Mega_Shield`

The PCB was manufactured using [JLCPCB](https://cart.jlcpcb.com/quote?stencilLayer=2&stencilWidth=100&stencilLength=100&stencilCounts=5&plateType=1&spm=Jlcpcb.Homepage.1010).  
To order it, download the ZIP file located at:  
`Arduino_Mega_Shield/production/Arduino_Mega_Shield.zip`  
and upload it directly to the quote section on their website.

> ❗ **WARNING:** Do NOT exceed 5A through the PCB.

### Features

- 4 motor channels compatible with different drivers (e.g., BTS7960 or other PWM drivers)
- Support for stepper drivers (TMC2209 or A4988) on each motor channel
- Dedicated encoder port for each motor channel
- Configurable stepper microstepping via solder pads on the back*
- I2C and UART connectors for sensors
- Joystick connector for optional manual control
- Buzzer and RGB LED for improved user experience
- 10 switch input ports

### Design Overview

To maximize versatility, the PCB includes 4 motor ports. Each port can be used with either a stepper motor or a driver for a DC motor. Also, both can be used with an encoder.
> ❗ **DISCLAIMER:** Support for stepper motor drivers is included in the PCB design but has not been tested. Use at your own risk.

All encoder and switch inputs are connected to interrupt-capable pins for improved responsiveness and accuracy.

The image below shows the general wiring and layout of the PCB.

<img width="1153" height="842" alt="PCB SCHEMATICS" src="https://github.com/user-attachments/assets/69e7cafd-4648-422a-b50c-e24a179340c6" />

*On the back of the PCB, you have pad where you can easily solder the MS subdivision setting to the GND or VCC depending of what you want


<img width="600" height="417" alt="Capture d’écran 2026-03-29 084229" src="https://github.com/user-attachments/assets/d550cedb-2283-44f3-b9f1-df5eef78cc17" />


