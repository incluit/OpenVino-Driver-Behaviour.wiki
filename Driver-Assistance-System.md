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

Pressing the `E` key turn on or turn off the engine respectively.

_Caution: If you have the "Detections Results" window open (which is generated when running our development), take special care in not pressing any key, because it stops the execution._

Once the truck engine is on, the "Driver Assistance System" starts

If you turn off the engine, "Driver Assistance System" stops.

image::https://github.com/incluit/OpenVino-For-SmartCity/blob/master/images/DAS_Enablement.gif[Enablement]

## Driver Assistance System Enablement without Simulator
If the compilation don't include the simulator, Driver Assistance System starts automatically.

# Behavior Detection Events

The system has 2 alarm systems according to the behavior of the driver, one for drowsiness and other for distraction.

The logics for each of the alarms are the following.

## Alarm Logic with Simulator
### Distraction Alarm
1. "Eye out of road" detected (inferred by Head Position) when [GearStatus = Driving] and [VehicleSpeed > 5 kmh].
2. "Eye out of road" not detected (inferred by Head Position) when Gear Status = Reverse.
3. "Eye out of road" not detected (inferred by Head Position) when Gear Status = Parking.
4. "Stop looking at (...)" detection (inferred by Head Position) when [GearStatus = Driving] and [VehicleSpeed > 2 kmh].
5. "Stop looking at (...)" detection (inferred by Head Position) when [GearStatus = Reverse] and [VehicleSpeed > 2 kmh].
6. "Stop looking at (...)" not detected (inferred by Head Position) when [GearStatus = Parking].

image::https://github.com/incluit/OpenVino-Driver-Behaviour/blob/master/img/Behavior%20Events%20Recognition.gif[Events]

At each detection: Low Alarm Sound + Report Event.

### Drowsiness Alarm

**Alarm Level (VUmeter in Dashboard)**
* 0% - 40% -> Normal Drowsiness (Green)
* 40% - 70% -> Drowsiness Warning (Yellow) -> Low Alarm Sound + Report Event
* 70% - 100% -> Critical drowsiness (Red) -> High Alarm Sound + Report Event

**Alarm Level Logic**

**Consideration:**
* Max Drowsiness value: 100.
* Every second without event: Subtract 0.5 from the total
* The values are increased only if GearStatus is different of parking.

**Normal Drowsiness condition:**
* Yawn: 10
* Blink: 5 * msegs / 1000

**Warning and Critical condition:**
* Yawn: 5
* Blink: 10 * msegs / 1000
* Header: 30

## Alarm Logic without Simulator
* Driver Assistance System starts directly.
* Alarm Distraction: It works, but it does not use the data of the truck.