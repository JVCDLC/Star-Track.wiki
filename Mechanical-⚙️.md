This page contains all the information to build the system. All the material needed is listed in [[Bill of Material]].
######## d

You can find all the related CAD here : https://cad.onshape.com/documents/06bf23f97a46d342cd26a340/w/9534b8cbd1539cb87ada2126/e/d9130ce2204f6848c99a1028


### Recommended Improvements

For parts inside the gearboxes, it is better to use a filament such as nylon, but it is more complex and costly to print. Another acceptable option is ABS. Both materials can tolerate higher temperatures and offer a lower friction coefficient. It is also possible to add a lubricant, such as PTFE grease, to further reduce friction and improve longevity. Using PLA without lubrication can work (the initial proof of concept was fully printed in PLA), but backlash and wear will occur much faster. Additionally, light sanding of the surfaces that are in contact during movement can help reduce friction and improve performance.


## 3D printed part
By default, all 3D-printed components require a quantity of one. Parts requiring multiple copies are identified by a prefix in their filename. For example, (2X) CYCLOIDAL DISK 23.stl indicates that two units must be printed for a successful Star-Track assembly.

### Default Print Settings
Unless specified otherwise in the exceptions table below, all parts should be printed using these standard settings:

- Walls: 4
- Infill: 15%
- Supports: Enabled

### Print Settings Exceptions 
| Part | Quantity | Wall | Infill |
| ----- | ----- | ----- | ----- |
| [DEC ECCENTRIC SHAFT.stl](https://github.com/JVCDLC/Star-Track/blob/1fcfb3824232e196c38da5018222b40d543bc8ec/3D%20prints%20files/014%20-%20CYCLOIDAL%20GEARBOX/DEC%20ECCENTRIC%20SHAFT.stl) | 1 | 3 | 100% |
| [RA ECCENTRIC SHAFT.stl](https://github.com/JVCDLC/Star-Track/blob/1fcfb3824232e196c38da5018222b40d543bc8ec/3D%20prints%20files/014%20-%20CYCLOIDAL%20GEARBOX/RA%20ECCENTRIC%20SHAFT.stl) | 1 | 3 | 100% |
| [ECCENTRIC SHAFT.stl](https://github.com/JVCDLC/Star-Track/blob/1fcfb3824232e196c38da5018222b40d543bc8ec/3D%20prints%20files/014%20-%20CYCLOIDAL%20GEARBOX/ECCENTRIC%20SHAFT.stl) | 1 | 3 | 100% |
| [OUTPUT SHAFT.stl](https://github.com/JVCDLC/Star-Track/blob/1fcfb3824232e196c38da5018222b40d543bc8ec/3D%20prints%20files/014%20-%20CYCLOIDAL%20GEARBOX/OUTPUT%20SHAFT.stl) | 1 | 3 | 100% |
| [TELESCOPE TO TRIPOD MOUNT.stl](https://github.com/JVCDLC/Star-Track/blob/1fcfb3824232e196c38da5018222b40d543bc8ec/3D%20prints%20files/009%20-%20TRIPOD%20BRACKET/TELESCOPE%20TO%20TRIPOD%20MOUNT.stl) | 1 | 8 | 15% |
| [TELESCOPE MOUNT.stl](https://github.com/JVCDLC/Star-Track/blob/1fcfb3824232e196c38da5018222b40d543bc8ec/3D%20prints%20files/OTHER/TELESCOPE%20MOUNT.stl) | 1 | 8 | 15% |

## Assembly
The information below serves as a reference guide for assembling the main components of the Star-Track. For a comprehensive 3D visualization and interactive view of the assembly, please visit the [Star-Track OnShape project](https://cad.onshape.com/documents/06bf23f97a46d342cd26a340/w/9534b8cbd1539cb87ada2126/e/d9130ce2204f6848c99a1028). All required parts list exclude 3D prints. Following assembly the order presented in this page will ensure smooth assembly.
 
### FOCUS
Required parts
| Part | Quantity |
| ----- | ----- |
| 50:1 Metal Gearmotor 37Dx70L mm 12V with 64 CPR Encoder | 1 |
| Limit switch | 1 |
| M3 x 0.5 mm x 16 mm, socket head screw | 4 |
| M3 x 0.5 mm x 8 mm, socket head screw | 2 |
| M2 x 0.4 mm x 16 mm, socket head screw | 2 |
<img width="700" height="auto" alt="Screenshot 2026-04-01 145532" src="https://github.com/user-attachments/assets/eb3e6a23-18e7-488a-900d-e053154de7c8" />

### RA Cycloidal Gearbox
Required parts
| Part | Quantity |
| ----- | ----- |
| 165 RPM HD Premium Planetary Gear Motor w/Encoder | 1 |
| 6814 Bearing | 1 |
| 6704 Bearing | 6 |
| 688 Bearing | 1 |
| M3 x 0.5 mm x 35 mm, socket head screw | 12 |
| M3 x 0.5 mm x 30 mm, socket head screw | 6 |
| M3 x 0.5 mm x 16 mm, socket head screw | 8 |
| M3 x 0.5 mm x 12 mm, socket head screw | 6 |
| M3 x 0.5 mm x 8 mm, socket head screw | 4 |
| M3 x 0.5 mm, hex nuts | 24 |
<img width="700" height="auto" alt="Screenshot 2026-04-01 144756" src="https://github.com/user-attachments/assets/e631ad11-381c-4b4f-9122-626e5403f22e" />

### DEC Cycloidal Gearbox
Required parts
| Part | Quantity |
| ----- | ----- |
| 165 RPM HD Premium Planetary Gear Motor w/Encoder | 1 |
| 6814 Bearing | 1 |
| 6704 Bearing | 3 |
| 688 Bearing | 1 |
| M3 x 0.5 mm x 30 mm, socket head screw | 6 |
| M3 x 0.5 mm x 25 mm, socket head screw | 4 |
| M3 x 0.5 mm x 16 mm, socket head screw | 14 |
| M3 x 0.5 mm x 8 mm, socket head screw | 4 |
| M3 x 0.5 mm, hex nuts | 16 |
<img width="700" height="auto" alt="Screenshot 2026-04-01 144614" src="https://github.com/user-attachments/assets/1d146943-e30a-4048-b8bf-46f5195f1cc7" />

### Gearbox Joint
Required parts
| Part | Quantity |
| ----- | ----- |
| RA GEARBOX | 1 |
| DEC GEARBOX | 1 |
| 8 mm x 500 mm, metal rod | 1 |
| M3 x 0.5 mm x 25 mm, socket head screw | 2 |
| M3 x 0.5 mm x 16 mm, socket head screw | 44 |
| M3 x 0.5 mm x 12 mm, socket head screw | 16 |
| M3 x 0.5 mm x 8 mm, socket head screw | 11 |
| M2 x 0.4 mm x 16 mm, socket head screw | 2 |
| M3 x 0.5 mm, hex nuts | 32 |
<img width="700" height="auto" alt="Screenshot 2026-04-01 150746" src="https://github.com/user-attachments/assets/d684f70a-66f1-48e6-ad01-ea8de85da9e5" />

### Base and Electrical Skeleton
Required parts
| Part | Quantity |
| ----- | ----- |
| GEARBOX JOINT | 1 |
| M3 x 0.5 mm x 12 mm, socket head screw | 83 |
| M3 x 0.5 mm x 10 mm, socket head screw | 14 |
| M3 x 0.5 mm x 8 mm, socket head screw | 16 |
| M2 x 0.4 mm x 8 mm, socket head screw | 6 |
| M2 x 0.4 mm x 6 mm, socket head screw | 12 |
| M3 x 0.5 mm, hex nuts | 26 |
<img width="700" height="auto" alt="Presentation1" src="https://github.com/user-attachments/assets/7786ac9d-b585-461c-b1b8-77d2bc992586" />

### Limit Switch
Required parts
| Part | Quantity |
| ----- | ----- |
| LIMIT SWITCH | 4 |
| M3 x 0.5 mm x 12 mm, socket head screw | 2 |
| M2 x 0.4 mm x 10 mm, socket head screw | 6 |




