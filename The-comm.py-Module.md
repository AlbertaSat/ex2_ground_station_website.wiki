The [comm.py](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/comm.py) module is the main point of interaction between this application and the satellite. It acts a client to both, and interprets commands sent from the operator to the satellite, and also interprets telemetry sent from the satellite. 

## Behaviour
While the comm.py module runs, it polls the `communications` table of the database that the web application runs on every 5 seconds (this time interval may be changed in the future). See [here](https://github.com/AlbertaSat/ex2_ground_station_website/blob/5a975e3931701b3dce89b2cc7bb3e58e5411f0fb/comm.py#L136) for the line of code that sets this value. Each poll, the comm.py module will execute a query to check whether there are any communications where `is_queued==true && receiver=='comm'`. If there are, it will send these commands to the satellite and,
- If the response is received successfully, the response is logged and the `is_queued` value of the communication object that was sent to the satellite will changed to `false` denoting that it has successfully completed
- Otherwise, an error message will be logged (printed to stdout) and the `is_queued` value of the communication object will remain unchanged (assumption here is that the communication failed for network reasons so the comm.py module will try sending the communication again next polling iteration)

## Extension
To extend the comm.py module, there are 4 files of interest in the root directory of the project:

### [comm.py](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/comm.py)
Acts a loop for constantly checking commands sent by an operator in the communications table, and sending them to a socket.  
If no function is defined for that command, the command string will be sent by default.

### [gs_commands.py](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/gs_commands.py)
_Note that this module is not used in the current implementation of comm.py - integration of this module needs to be tested and then incorporated..._

Additional functionality for commands can be implemented here. The return value is what is to be sent, or None if nothing is to be sent.

Defined functions must be added to the gs_commands dictionary, with the command string as the key, and the function as the value, in order for comm.py to interpret commands properly.

Handling satellite responses is also implemented here, through the function handle_response(). By default the satellite response is posted to the communication table. **When this module is integrated, this functionality must be modified to update the `is_queued` value of the communication that was sent upon a successful response.**

### [automation.py](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/automation.py)
This module posts the commands in [automation.txt](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/automation.txt) (a file with commands separated by newlines) to the communications table with an `is_queued` value of `true` and a `receiver` value of `'comm'`, which will result in them being sent to the satellite by comm.py during its next polling iteration.

The script then loads the next passover time, and utlizes the linux `at` program to schedule the next time automation will run. You will need to install `at`, which can be done with `sudo apt-get install at` on Ubuntu.

### [seed_passover.sh](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/seed_passover.sh)
Run this script to schedule automation.py to run at the next passover time. Only necessary to run if no automation is scheduled (ie. passovers have ran out, or for initially setting up automation).