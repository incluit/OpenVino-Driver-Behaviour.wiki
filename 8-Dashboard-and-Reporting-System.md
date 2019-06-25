In order to present the dangerousness inference's results -taken from the integration between Driver Assistance and Driving Simulation-, we propose a _Cloud Architecture_ (as described in the previous [page](https://github.com/incluit/OpenVino-Driver-Behaviour/wiki/3-Architecture-Proposal)).

Regarding the _Dashboard System_, we have integrated our Driving Assistance system with _AWS IoT Core Services_ through MQTT messaging. By taking this integration as a starting point, we use AWS available tools such as Elastic Search + Kibana for rendering the evolution of the drowsiness/distraction indicators in real time.

Currently, with respect to the _Dashboard System_ interface we present the following components:
* Different real time Historic Diagrams for showcasing the evolution of both Drowsiness and Distraction status.
* Authorized Driver's photo.
* A map meant to show the vehicle's position and to notify the status changes (in-between and critical states).
* VU-Meters for both Drowsiness and Distraction that show the latest higher value registered by Driver Assistance System logic.

![](https://github.com/incluit/OpenVino-Driver-Behaviour/blob/master/img/Dashboard%20system.png)

Future feature development:
- Provide more complexity to the User's Interface.
- Integrate the Map display to a GPS system in order to provide information in real time (This will depend on each Fleet Management Control Center's GPS management tool)


