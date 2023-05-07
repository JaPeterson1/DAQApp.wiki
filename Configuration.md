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
The IP address of the server laptop on the local network is needed for the pi to connect to the server. The server should be set up in the router settings to have a static IP of 192.168.50.2. If this is not the case, you can check the server's ip by running ```ipconfig``` in the command prompt. 

### SQL_USER_NAME and SQL_PASSWORD
The username you want to connect to the server with. These can be configured in the MySQL workbench software on the server. 

### ARDUINO_PORT
The Arduino is the only device connected that uses the ACM protocol, so it will always be /dev/ttyACM0. 

### SOLAR_CHARGER_1_PORT
The port number of the first solar charger plugged in. If using the USB hub this will be the one closer to the wire.  

### SOLAR_CHARGER_2_PORT
The port number of the second solar charger plugged in. 
To determine these /dev/tty???? addresses you can run ```ls /dev/ > dev1.txt```, unplug (or plug back in if it was unplugged to start) the device, ```ls /dev/ > dev2.txt```, and then ```diff dev1.txt dev2.txt```. 
If any of the solar charge controllers need to be removed, their line in ```main.py``` creating them can be changed from ```solarCharger2 = solarchargerSim(constants.SOLAR_CHARGER_2_PORT)``` to ```solarCharger2 = solarcharger(constants.SOLAR_CHARGER_2_PORT)```. This can be done by editing the file on the pi in the same way you would [edit the configuration](configuration). 

### WIND_TURBINE_X_?
Set the constants for the wind turbine estimation equation. Details on the equation are [here](https://www.engineeringtoolbox.com/air-density-specific-weight-d_600.html) The WIND_TURBINE_#_EFFICIENCY variables must be experimentally determined. 