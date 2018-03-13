To facilitate easy configuration, all settings are located in the `configuration.js` javascript file, with each overarching setting class listed as a variable. (IE. `system`, `headingTape`, `speedTape`, etc.) We will cover setting details here:

![Config Example](https://raw.githubusercontent.com/wiki/knicholson32/stratux_ahrs/images/config_nbg.png)


| Class      | Variable           | Description                                                              |
| -----------|:------------------:| ------------------------------------------------------------------------:|
| **system** | ahrs.updateTimeout | Time (in ms) required for an AHRS source to timeout.                     |
| ---        | fmu.updateTimeout  | Time (in ms) required for an FMU source to timeout.                      |
| ---        | checkActiveTime    | Time (in ms) required for the whole system to reboot if no valid sources.|
| ---        | websocket_url      | URL of the AHRS websocket from stratux. Should remain constant.          |
| ---        | fmu_url            | URL of the fmu websocket from stratux. In development.                   |
| ---        | enable_fmu         | Enable flag for the FMU. In development, recommend that this be false.   |
| ---        | status_url         | URL of the status webpage from stratux. Should remain constant.          |
| ---        | simulate           | Simulation flag. Set to true to enable AHRS simulation mode.             |
| **headingTape** | range           | Range of degrees continually in view for the heading tape.             |
| ---             | ticks_per_number| Signifies how often a tick is displayed. 10 -> 0°, 10°, 20°,...        |

