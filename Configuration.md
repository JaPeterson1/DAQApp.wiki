## Overview of Constants file

All program variables can be edited in [constants.py](https://github.com/JaPeterson1/DAQApp/blob/master/constants.py). 

To edit the configuration, connect to the Pi over ssh (see [connecting to the Pi](connecting)). Then run enter into the terminal ```cd DAQApp``` and ```nano constants.py```. This will open a text editor that allows you to change the constants. 
The variables that can be adjusted are the server update frequency, the server connection credentials, the ports of all the devices, and the constants for the wind turbines.

```python
serverUpdateFrequency = 3600
averageResolution = 1/60

SQL_HOST_IP = "192.168.50.2"
SQL_USER_NAME = "daq"
SQL_PASSWORD = "pass"

ARDUINO_PORT = "/dev/ttyACM0"
SOLAR_CHARGER_1_PORT = "/dev/ttyUSB0"
SOLAR_CHARGER_2_PORT = "/dev/ttyUSB1"

WIND_TURBINE_1_EFFICIENCY = .2 #*100%
WIND_TURBINE_1_RADIUS_METERS = 1 #m
WIND_TURBINE_1_AIR_DENSITY = 1.2 #kg/m^3

WIND_TURBINE_2_EFFICIENCY = .05 #*100%
WIND_TURBINE_2_RADIUS_METERS = 1 #m
WIND_TURBINE_2_AIR_DENSITY = 1.2 #kg/m^3
```

## Meaning of the variables
### Server update Frequency
This is the time, in seconds, between each update to the server. For example, if this number is 3600, the program will wait 1 hour between sending a data snapshot to the server.
### Average Resolution
The sensor data is sampled more frequently than the data is sent to the server and averaged to smooth out inconsistencies in data from clouds, gusts, or other unpredictable factors. The sensors will update every ```serverUpdateFrequency*averageResolution``` seconds. If ```serverUpdateFrequency``` is 3600 and ```averageResolution``` is 1/60, then the sensors will be sampled once per minute, and the average of 60 samples will be sent to the server each hour.

### SQL_HOST_IP
The IP address of the server laptop on the local network is needed for the pi to connect to the server. The server should be set up in the router settings to have a static IP of 192.168.50.2. If this is not the case, you can check the server's 
