Welcome to the stratux_ahrs wiki!

Here, the correct operation of the app will be explained, as well as details on how to contribute end customize the app for specific uses.

# How to Tell Information is Valid
![alt text](https://raw.githubusercontent.com/wiki/knicholson32/stratux_ahrs/images/invalid.png "AHRS Invalid")

The above image shows what the display looks like when it suspects that data is not valid. This can be caused by a few things:
- There is no AHRS connected (ADS-b off)
- The phone is not on the same network as the AHRS (wrong network)
- The [ADSb doesn't have a AHRS module](https://github.com/cyoung/stratux/wiki/All-About-AHRS) (invalid hardware)
- There is some other error with the data being received (bad data)

If this issue persists and it is believed that the data should be good (working ADS-b, stopped working "out of the blue", etc.) a good first step is to [close the app](https://www.macworld.com/article/2969848/ios/how-to-close-apps-on-your-iphone-or-ipad.html) and restart it.

There may be times where only portions of the display are shown to be "invalid". This can signify a failure of one system in particular. For example, if the "GPS GS" and "GPS TRK" tapes are invalid, a GPS issue might be the culprit. In this case, it is recommended to look at the _GPS Sat Count_ badge to see if the system has any satellites. In the above image, the badge is showing _"-"_, which signifies that there are no valid satellites being used. 

### Understand where the data comes from:
There are 3 primary sources of data that the AHRS displays:
- GPS - Used for GPS Speed, GPS Ground Track, and GPS Speed (if selected)
- IMU (inertial measurement unit) - Used for AHRS attitude information
- Pressure Sensor (Usually attached to the IMU) - Used for Baro Altitude

Each of these sources are relatively independent, so understanding which metrics are dependant on each source can help troubleshoot issues. As a rule of thumb, if all sources are signified as "invalid", there is probably a communication issue between the display and Raspberry pi, especially if ADS-b traffic is correctly being displayed on Foreflight.

## Calibrate GYRO and Center Accelerometer
Before taking off, it is recommended to calibrate the GYRO at a minimum, to ensure there is no "drift" in flight. In my experience, calibrating on the ground before the run-up is the easiest time. Calibrating the Accelerometer can be done at this time, though it can also be done in the air when a better straight-and-level attitude can be assumed.

#### GYRO - On the ground
To calibrate the GYRO, click the "Roll XX°" field at the top right of the AHRS zone. A prompt will be displayed to ensure you want to proceed with the calibration. No message is displayed upon completion- simply allow about 3 seconds for the process to complete.

#### Accelerometer - On the ground or in flight
To calibrate the Accelerometer, click the "Pitch XX°" field at the top left of the AHRS zone. A prompt will be displayed to ensure you want to proceed with the calibration. No message is displayed upon completion- simply allow about 3 seconds for the process to complete.

## Change Altitude and Vertical Speed Source
Altitude and vertical speed can be computed from GPS data, or from pressure altitude data from the IMU's pressure sensor. As a rule of thumb, GPS altitude is closer to actual altitude, but pressure altitude from the IMU is more responsive and produces better vertical speed data. (NOTE: _If you have a pressurized cabin_, or _know your aircraft has a significant separation in cabin pressure vs. outside static pressure_, DO NOT use pressure altitude data. Stick to GPS altitude only.)

The source can be easily switched by clicking the teal Altitude Unit field below the altitude tape. The current source will always be displayed in the field ("Baro Altitude", for example).

## Configuration File
To facilitate easy configuration, all settings are located in the `configuration.js` javascript file, with each overarching setting class listed as a variable. (IE. `system`, `headingTape`, `speedTape`, etc.) We will cover setting details here:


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





## Simulation at Home
To make the display think there is stuff going on, the configuration file must be changed:
`configuration.js:`
- Set `system.simulate` to true. Note that this is the last variable in the "`simulate`" section.
If working on a local machine (not the Raspberry pi), set up a local webserver to test the result:
```unix
python -m SimpleHTTPServer 8000
```
Now visit the page in the browser via `localhost:8000`