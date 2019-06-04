"Driver Assistance System" integrates a functional logic with the driving simulation, that allows the user to detect different kinds of driver's behaviors, such as drowsiness indicators (blinks, yawns, head position) or distraction indicators (by detecting the head position). 

Furthermore, "Driver Assistance System" uses information from the vehicle (currently we are extracting vehicle data by using a ROS plug-in running along the Driving Simulation), that is filtered through functional logic for identifying specific vehicle's statuses in order to determine wheter if the system must be enabled/disabled.

Once enabled, the system's functional logic continues filtering vehicle's data in order to decide when a detected behavior should be considered as relevant in terms of potential dangerousness, for example:
* Given the [gearStatus=Reverse], when the user's [headPosition] changes to each side taking the eyes out of the road in front, the Driver Assistance System should not raise an alarm [EyesOutOfRoad] due to it is expected that when the vehicle moves in reverse the driver will look to the sides.
* Given the [gearStatus=Driving] and the [vehicleSpeed>5km/h], when the user blinks/yawns repeatedly, the Drivers Assistance System will detect this facil expressions as Drowsiness Status indicators. Once the Drowsiness Status reaches specific values, the system will raise an alarm notification 

(To see more about Drowsiness and Distraction status indicators and values please check Alarm System)

Once the simulator is integrated correctly, the system can use the "Vehicle Data" to determine logics such as initializing Driver Assistance and establish different types of alarms.

# Driver Assistance System Enablement

## Driver Assistance System Enablement with Simulator
To enable "Driver Assistance System" is necessary to have the ATS or ETS simulator open, and driving the corresponding truck.

Pressing the "E" key turn on or turn off the engine respectively.

_Caution: If you have the "Detections Results" window open (which is generated when running our development), take special care in not pressing any key, because it stops the execution._

Once the truck engine is on, the "Driver Assistance System" starts

If you turn off the engine, "Driver Assistance System" stops.

## Driver Assistance System Enablement without Simulator
If the compilation don't include the simulator, Driver Assistance System starts automatically.

# Behavior Detection Events
