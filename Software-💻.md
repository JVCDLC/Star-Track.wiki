## 1. Software Overview

The core logic of the system is to compartmentalize responsibilities between hardware and software layers:

* **The Arduino Mega:** Handles all low-level operations, including calibration, emergency stops, limit switches, and precise hardware motor control.
* **The Raspberry Pi:** Acts as the high-level controller. It manages communication with external devices (computer/smartphone), performs astronomical calculations to determine orientation, and sends movement commands to the Arduino.
* **Vision Processing:** The Raspberry Pi also manages image capture, autofocusing sweeps, and real-time object tracking/recentering.

---

## 2. Setup Guide

Follow these steps to configure the Raspberry Pi and compile the firmware for the Arduino.

### Requirements
* **Raspberry Pi:** Python 3.9+, OpenCV, Skyfield, PySerial, aiohttp, pyzmq, and the ZWO ASI SDK.
* **Arduino Mega 2560:** PlatformIO (for compiling and flashing the C++ firmware).
* **ZWO ASI camera:** The system works with this camera, the code could be modified to handle any camera.

### Step-by-Step Installation

#### Step 1: Setup the Python Virtual Environment
Navigate to the WebUI directory and create an isolated environment for the project dependencies.

```bash
cd "Software/Raspberry Pi/WebUI"
python3 -m venv .venv
source .venv/bin/activate
pip install -r ../../requirements.txt
```

#### Step 2: Install the ZWO ASI Camera Library
The system uses a ZWO ASI camera. You must download the official SDK and place the shared library in the system path:

```bash
# Assuming you have downloaded and extracted the ASI SDK
sudo cp libASICamera2.so /usr/lib/libASICamera2.so
```

#### Step 3: Generate SSL Certificates
To enable secure HTTPS access (required for modern browser joystick/touch features), generate local certificates:

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -sha256 -days 365 -nodes
```

#### Step 4: Make the Control Script Executable
```bash
chmod +x script/startrack_ctrl.sh
```

#### Step 5: Flash the Arduino
Using PlatformIO, compile and upload the refactored firmware to the Mega 2560.

```bash
cd "../../Software/Arduino Mega 2560"
pio run -e megaatmega2560_refactored -t upload
```

#### Step 6: Run the System
Start the system in hardware mode. Use `offline` to create a hotspot, or `online` to connect to existing Wi-Fi.

```bash
cd "../Raspberry Pi/WebUI"
./script/startrack_ctrl.sh online hardware
```

#### Step 7: Connect to the WebUI
Open a web browser to access the control interface.
* **Offline Mode:** Connect your device to the Raspberry Pi's hotspot (Default SSID: `StarTrack_Unit1`) and navigate to `https://192.168.4.1`. 
* **Online Mode:** Navigate to `https://<RASPBERRY_PI_IP>` on your local network. 
* *Note:* The control script defaults to serving on port 443. If you bypass the script and run `main.py` directly, it defaults to port 8443. Because the system uses self-signed certificates, you will need to accept the browser security warning to proceed.

---

## 3. System Architecture: Raspberry Pi

The Pi acts as the "brain," split into three interconnected modules:

### A. WebUI (`main.py`)
* **Role:** The central hub hosting the UI and managing system states.
* **Features:** Uses `aiohttp` for an async web server and WebSockets for low-latency control. It explicitly manages user permissions by maintaining a `commander_queue` and a `joystick_queue`, allowing multiple clients to seamlessly share control of the telescope. 
* **Exchange:** Publishes video frames via **ZeroMQ (ZMQ)** (`ipc:///tmp/video_feed`) using a Publisher/Subscriber model, which prevents frame processing from blocking the main web server.

### B. Astronomic Operator (`astronomic_operator.py`)
* **Role:** The mathematical engine for tracking celestial objects.
* **Features:** Uses `skyfield` to calculate the Hour Angle and Declination of targets based on live GPS and time. Applies sidereal tracking to compensate for Earth's rotation.
* **Exchange:** Maintains a `MotorLink` serial connection to the Arduino. It utilizes a simple numeric acknowledgement protocol (`0` = rejected, `1` = accepted/moving, `2` = done/idle) to safely track hardware states. It merges vision tracking errors and joystick offsets to calculate final motor steps.

### C. Vision System (`vision_system.py` & `VisionCoordinator`)
* **Role:** Processes camera feeds for automation.
* **Features:** * **Autofocus:** Executes a 3-pass dynamic sweep system (at speeds of 1000.0, 600.0, and 350.0 ticks/s) using a Laplacian variance algorithm (`cv2.Laplacian`) to map focus scores across the motor's travel range.
    * **Target Tracking:** Uses morphological operations and `cv2.findContours` to lock onto the brightest object.
* **Exchange:** Calculates positional errors (dx, dy) and pushes them to the Astronomic Operator for real-time mount correction.

---

## 4. System Architecture: Arduino Mega 2560

The firmware manages all low-level control tasks, including calibration, movement to position, and limit switch handling. It is built using a class-based structure to ensure modularity and reduce code duplication. The system controls the three axes of the telescope: Right Ascension (RA), Declination (DEC), and Focus. It also reads encoder and limit switch signals through a centralized interrupt-based system.

### Main Components
* **`mount_controller.hpp/cpp`:** The top-level controller that parses serial commands, routes commands to the correct motor, checks overall mount status, prints debug states, and runs self-tests. It features a dual PID architecture: the RA and DEC axes use standard Position PID loops, while the Focus motor utilizes both a Position PID and a dedicated Speed PID to facilitate smooth, continuous motion during autofocus sweeps. It actively manages staggered motor starts (`m_pendingRa`, `m_pendingDec`) to prevent electrical current spikes when moving multiple axes simultaneously.
* **`serial_protocol.hpp/cpp`:** Parses incoming ASCII commands into a strictly typed `SerialCommand` struct so the mount can be seamlessly controlled from the Raspberry Pi. Valid actions include `STOP_ALL` (0), `MOVE_ABSOLUTE` (1), `MOVE_WITH_SPEED` (2), `CALIBRATE_ALL` (3), `MOTION_SELF_TEST` (5), and runtime `SET_PID` (7).
* **`motor_base.hpp/cpp`:** The common core for all motor state machines. It handles the universal logic for calibration routines, position control, safety envelope enforcement, and motion updates.
* **`bts7960_motor.hpp` / `md13s_motor.hpp`:** Specific hardware control implementations tailored to the two different types of motor drivers used for the axes.
* **`interrupt_hub.hpp/cpp`:** Centralizes hardware interrupts for encoders and limit switches, reading the pins into an aggregated bitmap (`readSwitchBitmap`) for real-time system safety monitoring.

### Workflow
1.  **Startup:** On boot, the code immediately configures the hardware timers (`TCCR1B`, `TCCR2B`, `TCCR4B`, `TCCR5B`) to enable high-frequency, silent PWM motor control. It then initializes serial communication, attaches hardware interrupts via the `InterruptHub`, and initializes the motor objects.
2.  **Main Loop:** In each fast-running cycle, the system:
    * Reads serial input from the Raspberry Pi and converts it into structured commands.
    * Updates the PID loops for all three axes and sends the newly calculated PWM signals directly to the motor drivers.
    * Evaluates safety constraints (such as checking the hardware limit switches configured for the RA, DEC, and Focus axes) and updates the global mount state.
    * Periodically transmits telemetry, position data, and debug logs back to the Raspberry Pi to maintain the synchronization loop.

---

## 5. Potential Improvements

* **Security Enhancements:** The `BRIDGE_PIN` used for administrative WebUI access is currently hardcoded to `"1234"`. This should be migrated to an environment variable or stored as a cryptographic hash.
* **Serial Protocol Robustness:** The Arduino command parser utilizes a fixed 96-byte buffer (`kBufferSize`). Adding a CRC checksum to the serial string formatting would prevent partially dropped or corrupted packets from causing erratic motor behavior.
Here are the bullet points formatted professionally for the 
* **Micro-Correction & PID Tuning:** Refine the PID loop parameters (such as proportional/derivative gains and the reverse-kick logic) to enhance the accuracy and smoothness of small, precise movements on the equatorial mount.
* **Advanced Autofocus Synchronization:** Optimize the focus logic to operate faster and with higher precision. Currently, communication latency between the Raspberry Pi and the Arduino Mega 2560 can slightly desynchronize video frames from motor steps during an auto-sweep. Consolidating the focus motor control and video processing to run cohesively—or deeply synchronizing their hardware timestamps—would provide exact frame-to-step mapping. 
* **True Hardware Emergency Stop:** Ensure the software's emergency stop button strictly propagates down to the hardware level, immediately cutting power or halting PWM signals to all motors, rather than just clearing the active mission state in the WebUI.
* **Fault Resilience & Power Monitoring:** Implement a robust fail-safe mechanism to detect when a motor loses power or the battery dies. Upon failure, the system should halt all serial command transmissions, enter a safe standby mode to allow for safe battery replacement or charging, and require explicit user confirmation before resuming operations.
* **Deep-Sky Image Rendering (RAW16 to RGB):** Currently, faint stars requiring 16-bit depth (`RAW16`) cannot be seen in the live feed because web browsers do not support 16-bit video streaming. Developing a backend debayering and tone-mapping pipeline to dynamically convert and compress `RAW16` data into optimized `RGB` values would make deep-sky objects visible in the WebUI.
* **Responsive UI/UX Design:** Address various CSS and HTML layout issues to ensure the dashboard, video feed, and joystick controls adapt fluidly across different devices, screen sizes, and orientations.
* **Native RAW Capture & Astrophotography Pipeline:** Currently, while the camera operates in `RAW16` mode for deep-sky targets, the software automatically debayers the images for `.png` captures and downscales the output to 8-bit compressed formats for `.avi` video recording. The capture pipeline should be upgraded to save pure, un-debayered sensor data in professional astrophotography formats. Additionally, integrating computational features like live stacking (automatically aligning and integrating multiple short exposures on-the-fly to reduce noise) alongside dark/flat frame calibration would drastically enhance the system's professional imaging capabilities (You might consider using a better computing unit then the Raspberry Pi 5, because it already struggles to do the actual computation without all those add-ons).