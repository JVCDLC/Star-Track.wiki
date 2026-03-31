The main logic of the code is to compartmentalize responsibilities between systems.
The Arduino handles all low-level operations, including calibration, emergency stop, limit switches, and hardware control.  
A Raspberry Pi is used for high-level control. It manages communication with external devices (computer or phone) and performs all necessary calculations to determine the telescope’s orientation. It then sends commands to the Arduino to properly align the telescope.
The Raspberry Pi also handles vision-related processing, such as image stacking, autofocus, and object recentering.

---

## Orientation and User Connection

## Vision

## Arduino Code
This code manages all low-level control tasks, including calibration, movement to position, and limits switchs handling. It is built using a class-based structure to ensure modularity and reduce code duplication. The system controls the three axes of the telescope: Right Ascension (RA), Declination (DEC) and Focus. It also reads encoder and limit switch signals through a centralized interrupt-based system.

### Main components
- `mount_controller.hpp/cpp`: the top-level controller that
  - parses serial commands,
  - routes commands to the correct motor,
  - checks overall mount status,
  - prints debug state,
  - runs self-tests.
- motor_base.hpp: the common core for all motor state machines for calibration, position control, safety, and motion updates.
- bts7960_motor.hpp and md13s_motor.hpp: specific control for each type of driver for the two types of motors.
- `serial_protocol.hpp/cpp`: parses simple serial commands so the mount can be controlled from the Raspberry Pi.

### How it works
- On startup, the code sets up timers to have a silent motor control, serial communication, interrupts and motor objects.
- In each loop cycle, the code:
  - Reads serial input and converts it into commands
  - Update PID and send new PWM to the motors
  - Send status periodically to the Raspberry Pi




