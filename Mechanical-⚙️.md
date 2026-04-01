This page contains all the information to build the system. All the material needed is listed in [[Bill of Material]].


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
|[https://github.com/JVCDLC/Star-Track/blob/1fcfb3824232e196c38da5018222b40d543bc8ec/3D%20prints%20files/014%20-%20CYCLOIDAL%20GEARBOX/DEC%20ECCENTRIC%20SHAFT.stl](https://github.com) DEC ECCENTRIC SHAFT.stl | 1 | 3 | 100% |
| 014 - CYCLOIDAL GEARBOX/RA ECCENTRIC SHAFT.stl | 1 | 3 | 100% |
| 014 - CYCLOIDAL GEARBOX/ECCENTRIC SHAFT.stl | 1 | 3 | 100% |
| 014 - CYCLOIDAL GEARBOX/OUTPUT SHAFT.stl | 1 | 3 | 100% |
| 009 - TRIPOD BRACKET/TELESCOPE TO TRIPOD MOUNT.stl | 1 | 8 | 15% |
| OTHER/TELESCOPE MOUNT.stl | 1 | 8 | 15% |


