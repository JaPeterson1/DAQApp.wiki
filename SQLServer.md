The SQL server is expected to be connected to the network. Credentials and IP address are expected to be provided in the constants file. 

A database named daqdb is created, with a table named datapoints. This table contains the timestamp of the datapoint, as well as the solar power from each charge controller, wind power from each turbine (estimated), the load power, the wind speed, and the solar intensity. 

If the server is disconnected at program start, it will throw an error and exit. If it disconnects sometime later the program will attempt to reconnect.

To clear the table, run ```python3.10 clearDatabase.py``` on the SSH terminal on the PI. 
