1. Robot Base  

1.1. Ground Based  
Non-Req: False	Safety:False  
The Grover base shall be a Rover Robotics 2WD Rover Pro.  
  
1.2. ROS2  
Non-Req: False	Safety:False  
The Grover software shall be written in ROS2.  

1.3. C++ based  
Non-Req: False	Safety:False  
The Grover software should be written in C++.  

1.4. The Main Computer  
Non-Req: False	Safety:False  
The main processing unit shall be XXXX.  

1.5. Communication  
Non-Req: False	Safety:False  
Grover shall communicate with the network from a WIFI USB adaptor and connect to an external router.  

1.6. Teleop  
Non-Req: False	Safety:False  
Grover shall respond to commands from an XBox controller for movement.  
	
2. Sensors  

2.1. IMU  
Non-Req: False	Safety:False  
The IMU shall be a VN-100 Rugged IMU connected to the main PC by USB.  

2.2. Lidar  
Non-Req: False	Safety:False  
The Lidar shall be a Velodyne Puck connected to the main PC by an ethernet port.  

2.3. Camera  
Non-Req: False	Safety:False  
The Camera shall be Intel RealSense Depth Camera D455a connected to the main PC by an USB 3.0t port.  

2.4. GPS  
Non-Req: False	Safety:False  
The GPS shall XXXXXXX.  

2.5. XBox controller sensor  
Non-Req: False	Safety:False  
Grover shall have an XBox controller sensor connected to the main PC by an USB port.  

3. Indicators  

3.1. Output LEDs  
Non-Req: False	Safety:False  
Grover shall have a RGB LED strip to indicate global robot states.  

3.2. Display Screen  
Non-Req: False	Safety:False  
Grover shall have a display screen to display robot operation..  

3.3. Display IP Address  
Non-Req: False	Safety:False  
Grover shall display the current WIFI IP address on the display screen.  

4. Functions  
Non-Req: False	Safety:False  
Grover shall receive tasks from the Harmony Task Server.    

Note: Knowledge of the types of tasks given are known and all of the software to perform the tasks will be written on Grover.
Mapping  

4.1. Create map  
Non-Req: False	Safety:False  
Grover shall be able to use the sensors to map out the environment.  

4.2. Read Map  
Non-Req: False	Safety:False  
Grover, unless asked to create a map, shall use a prebuilt map to navigate the environment.  

4.3. Localized Path planning  
Non-Req: False	Safety:False  
When asked to navigate to a waypoint, Grover shall use localized path planning to avoid unexpected obstacles not recorded on the map.  

5. Locations  

5.1. Internal Waypoints  
Non-Req: False	Safety:False  
Grover shall have a set of waypoints programmed in either map coordinates or GPS locations.  

Note: These way points change depending on what map Grover is using.

5.2. External Waypoints  
Non-Req: False	Safety:False  
Grover shall be able to receive waypoints from the Harmony Task Server either map coordinates or GPS locations.  

Note: These waypoints are stored in a separate data store on Grover and will be removed on power cycle.

5.3. ArUco Markers  
Non-Req: False	Safety:False  
If Grover encounters ArUco Markers it shall ask the Harmony Task Server for the name and location of the marker.  

Note: ArUco markers are used for docking stations

5.4. ArUco Marker Name Navigation  
Non-Req: False	Safety:False  
If the Harmony Task Server asks Grover to navigate  to a named  ArUco Marker it shall stop all other tasks and navigate to that marker.  

5.5. ArUco Marker storage 
Non-Req: False	Safety:False  
Grover shall permanently store the name, marker, and marker location for a named map.  

Note: If the map name is different then the Marker Map name it will ignore that marker.  

5.6. Dock waypoint  
Non-Req: False	Safety:False  
Grover shall have a permanent waypoint for each map that indicates the main docking station labeled ‘DOCK01’  

Note: Other docking stations can be waypoints or ArUno markers, those stations will be labeled ‘DOCKXX’, where XX is the number of the station.  

6. Behaviour  

6.1. Build Map  
Non-Req: False	Safety:False  
Grover shall clear the current map and start to create a new map.  When this behaviour is finished the map will be sent to the Harmony Task Server.

6.2. Patrol Waypoints  
Non-Req: False	Safety:False  
Grover shall undock, move to each of the internal waypoints, take a picture of what is there and send the picture to the Harmony Task Server.  Once done with all waypoints, dock at the nearest dock.

6.3. Discovery  
Non-Req: False	Safety:False  
Grover shall receive a starting waypoint from the Harmony Task Server, undock, drive along a wall starting at the waypoint to check for new details.  Once the wall finished dock at the nearest dock.

6.4. Run Path  
Non-Req: False	Safety:False  
Grover shall receive a set of waypoints from the Harmony Task Server, undock, drive to the waypoints in order.  Once finished dock at the nearest dock.

6.5. Check Gauges  
Non-Req: False	Safety:False  
Grover shall receive a set of waypoints for gauses from the Harmony Task Server, undock, drive to the closest unvisited waypoints and take a reading of the gauge.  Once finished dock at the nearest dock.

6.6. Find Objects  
Non-Req: False	Safety:False  
Grover shall receive a set of waypoints from the Harmony Task Server and a Tensorflow object model, undock, drive to the waypoints in order, and report the location of any objects in the model.  Once finished dock at the nearest dock.

6.7. Wait Time  
Non-Req: False	Safety:False  
Grover shall receive length of time to wait from the Harmony Task Server, it will wait that amount of time before running the next task. 
