# Electrical

## Overview
This section describes the general wiring of the Star-Track system, including the custom PCB and overall system connections.


## PCB
A custom PCB was designed to simplify wiring and ensure that all components can be connected using dedicated connectors.

The image below shows the general wiring and layout of the PCB.
<img width="1153" height="842" alt="PCB SCHEMATICS" src="https://github.com/user-attachments/assets/69e7cafd-4648-422a-b50c-e24a179340c6" />

All design files (schematics, PCB layout, and manufacturing files) can be found in the repository under:  
`/hardware/electrical/pcb`

The PCB was manufactured using [JLCPCB](https://cart.jlcpcb.com/quote?stencilLayer=2&stencilWidth=100&stencilLength=100&stencilCounts=5&plateType=1&spm=Jlcpcb.Homepage.1010). To command it you need to get the zip folder in (Arduino_Mega_Shield/production/Arduino_Mega_Shield.zip) and put it in the quote section in there web site.

---

## Wiring
The schematic below illustrates how all components are interconnected within the system.

An emergency stop has been added for safety purposes, allowing immediate shutdown of the system when needed.