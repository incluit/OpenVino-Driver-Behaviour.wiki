"Driver Assistance System" integrates a functional logic with the driving simulation, that allows the user to detect different kinds of driver's behaviors, such as drowsiness indicators (blinks, yawns, head position) or distraction indicators (by detecting the head position). 

Furthermore, "Driver Assistance System" uses information from the vehicle (currently we are extracting vehicle data by using a ROS plug-in running along the Driving Simulation), that is filtered through functional logic for identifying specific vehicle's statuses in order to determine wheter if the system must be enabled/disabled.

Once enabled, the system's functional logic continues filtering vehicle's data in order to decide when a detected behavior should be considered as relevant in terms of potential dangerousness, for example:
* Given the [gearStatus=Reverse], when the user's [headPosition] changes to each side taking the eyes out of the road in front, the Driver Assistance System should not raise an alarm [EyesOutOfRoad] due to it is expected that when the vehicle moves in reverse the driver will look to the sides.
* Given the [gearStatus=Driving] and the [vehicleSpeed>5km/h], when the user blinks/yawns repeatedly, the Drivers Assistance System will detect this facil expressions as Drowsiness Status indicators. Once the Drowsiness Status reaches specific values, the system will raise an alarm notification 

(To see more about Drowsiness and Distraction status indicators and values please check Alarm System)

Once the simulator is integrated correctly, the system can use the "Vehicle Data" to determine logics such as initializing Driver Assistance and establish different types of alarms.

# Driver Assistance System Enablement
Currently, the Driver Assistance System has different enabling option depending on the usage purposes. 
On the one hand, by following the "[Usage](https://github.com/incluit/OpenVino-Driver-Behaviour#usage)" instructions described in our Installation Guide, the user will be able to run the system through a console terminal, independently from the simulation, being able to validate all recognition models implemented. You will find not only example images/videos  but also the required command lines for running the system using your own camera device.

On the other hand, Driver Assistence System enablement can be executed along with the driving simulation, in order to relate enablement conditions to the available vehicle data, such as the vehicle ignition status. For further instructions on how to set up the driving simulation, please refer to the following [link](https://github.com/incluit/OpenVino-Driver-Behaviour/wiki/Integration-with-Driving-Simulation).

In first instance, given the driving simulation (using ROS2 plug-in) is set up and running, the Driver Assistance System will be paired to the vehicle's ignition status. While in the simulation, by pressing the `E` key the user will be able to "Turn on/Turn off" the vehicle's engine respectively. Once the engine is started, Driver Assistance System will initiate performing a driver's facial recognition in order to verify the person within the cockpit is an authorized driver. For this, we compare the face detected with a photo stored in a "Authorized drivers Data Base" (check [Driver Recognition](https://github.com/incluit/OpenVino-Driver-Behaviour#driver-recognition), and if they match, the Driver Assistance System will proceed to driver's behavior detection.

The use case for handling "Unauthorized Driver" detection is currently under development

_Caution: If you have the "Detections Results" window open (which is generated when running our development), take special care in not pressing any key, because it stops the execution._

![Enablement](https://github.com/incluit/OpenVino-Driver-Behaviour/blob/master/img/DAS_Enablement.gif)

## Driver Assistance System Enablement without Simulator
If the compilation don't include the simulator, Driver Assistance System starts automatically.

# Behavior Detection Events

The system has 2 alarm systems according to the behavior of the driver, one for drowsiness and other for distraction.

The logics for each of the alarms are the following.

