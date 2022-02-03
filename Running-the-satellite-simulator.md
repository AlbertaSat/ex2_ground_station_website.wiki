It is possible to simulate communication between the web application and the satellite using the following modules:
- the [comm.py module](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/comm.py)
- the [satellite simulator module](https://github.com/AlbertaSat/ex2_ground_station_website/tree/master/satellite_simulator)
- the [web application](https://github.com/AlbertaSat/ex2_ground_station_website/tree/master/groundstation)

## Setup
First open three terminal instances in the ex2_ground_station_website directory.

In each terminal instance, set the required environment variables for the web application using:

```bash
export PYTHONPATH=.
./env.sh
```

## Start the Satellite Simulator
In the first terminal instance, execute the following command to run the satellite simulator:

```bash
python3 satellite_simulator/sat_server.py
```

The satellite simulator executes for 10 minutes as defined [here](https://github.com/AlbertaSat/ex2_ground_station_website/blob/5a975e3931701b3dce89b2cc7bb3e58e5411f0fb/satellite_simulator/sat_server.py#L37) so if you plan on using it for a longer period of time, you can modify this line accordingly or re-run it thereafter.

## Start the comm.py Module
In the second terminal instance, execute the following command to run the comm.py module:

```bash
python3 comm.py
```

You will then be prompted by the program as to whether you want to connect to the satellite or the simulator. Enter `Y` or `y` followed by enter to connect to the simulator.

The comm.py module executes for 10 minutes as defined [here](https://github.com/AlbertaSat/ex2_ground_station_website/blob/5a975e3931701b3dce89b2cc7bb3e58e5411f0fb/comm.py#L142) so if you plan on using it for a longer period of time, you can modify this line accordingly or re-run it thereafter.

## Run the Web Application
In the third terminal instance, run the web application as described below.

If using docker to run the web application, install and run the docker container using the instructions outlined in [INSTALL.md](https://github.com/AlbertaSat/ex2_ground_station_website/blob/master/INSTALL.md). Once the web application is up and running, open it in a Google Chrome window and log in.

You can then use the Live Telecommands terminal to send commands to the satellite (simulator). Responses to commands executed since opening the Live Telecommands terminals will be displayed in the terminal. All communications (sent to satellite and received from satellite) can be viewed under the Logs screen.

You will also be able to see which commands are queued to be sent to the satellite (in accordance with the `is_queued` value associated with each communication log) during the next passover, under the Logs screen.