# Electrical

## Overview
This section describes the general wiring of the Star-Track system, including the custom PCB and overall system connections.


## PCB
A custom PCB was designed to simplify wiring and ensure that all components can be connected using dedicated connectors.
<img width="828" height="452" alt="Capture d’écran 2026-03-29 084140" src="https://github.com/user-attachments/assets/4998cc6a-cb92-4d49-9818-71bd9fe6e231" />

<img width="827" height="445" alt="Capture d’écran 2026-03-29 084021" src="https://github.com/user-attachments/assets/a9c70805-6ff1-4fc4-be44-27810ad5cd13" />

All design files (schematics, PCB layout, and manufacturing files) can be found in the repository under:  
`Arduino_Mega_Shield`

The PCB was manufactured using [JLCPCB](https://cart.jlcpcb.com/quote?stencilLayer=2&stencilWidth=100&stencilLength=100&stencilCounts=5&plateType=1&spm=Jlcpcb.Homepage.1010). To command it you need to get the zip folder in (Arduino_Mega_Shield/production/Arduino_Mega_Shield.zip) and put it in the quote section in their web site.
❗DON'T PASS MORE THAN 5A IN THE PCB
###Feature

- 4 Motors channel where you can use different drivers(BTS7960 or others drivers using pwm)
- On each motors channel, you can put TMC2209 or A4988 for stepper motor driver
- Each motors channel have a encoder port
- Possibility to solder on the back to choose precision for stepper motor*
- I2C and UART connector for sensors
- Joystick connector for possible manual control
- Buzzer and RGB diode for improve user experiance
- 10 ports for switches


To improve versatility, 4 motors ports are created. You can just to put a stepper motor or a DC motor with a encoder. Everything related to encoder and switch are connected to port that support interrupt. The image below shows the general wiring and layout of the PCB.
<img width="1153" height="842" alt="PCB SCHEMATICS" src="https://github.com/user-attachments/assets/69e7cafd-4648-422a-b50c-e24a179340c6" />
* On the back of the PCB, you have pad where you can easely solder the MS subdivision setting to the GND or VCC depending of what you want

<img width="600" height="417" alt="Capture d’écran 2026-03-29 084229" src="https://github.com/user-attachments/assets/d550cedb-2283-44f3-b9f1-df5eef78cc17" />
---

## Wiring
The schematic below illustrates how all components are interconnected within the system.

An emergency stop has been added for safety purposes, allowing immediate shutdown of the system when needed.


