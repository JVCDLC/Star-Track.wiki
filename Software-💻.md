The main logic of the code is to compartmentalize responsibilities between systems.
The Arduino handles all low-level operations, including calibration, emergency stop, limit switches, and hardware control.  
A Raspberry Pi is used for high-level control. It manages communication with external devices (computer or phone) and performs all necessary calculations to determine the telescope’s orientation. It then sends commands to the Arduino to properly align the telescope.
The Raspberry Pi also handles vision-related processing, such as image stacking, autofocus, and object recentering.

---

## Orientation and User Connection

## Vision

## Arduino Code



