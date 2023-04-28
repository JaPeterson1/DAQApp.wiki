# Connecting the PI to Wifi
The PI will automatically connect to the DAQ network. If it doesn't, you will need to either reboot it or plug in a monitor and mouse and connect to the WIFI using the GUI. 

# Connecting over SSH to the Pi
To connect to the PI, first connect the computer to the DAQ network. Then, open a command line and run ```ssh pi@192.168.50.3```. It will prompt you for the pi's password, refer to the passwords document for this information. 

## Using the SSH terminal
Now you have remote access to the pi's terminal. Run ```cd DAQApp``` to switch to the folder containing the application. 
- To edit a file, run ```nano {filename}``` to edit a file (for example, to edit the configuration file, you would run ```nano configuration.py```) 
- To list all the files, use the command ```ls```. 
- To run the program, use the command ```python3.10 main.py```. ***Note**: after running this command, closing the terminal or disconnecting from the pi will cause the program to exit. This command should usually only be run on the server laptop since it will not disconnect from the pi.*