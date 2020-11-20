There are many ways to water your garden or field.  Here is one way.
The main objective of this project is to learn Azure IOT and other services.

**High level objective:** automatically turn a drip system on when soil moisture reaches a certain level.

**Moving parts:**
* Mechanics of irrigation system
* Electro mechanics of water valve, its actuator, and soil moisture sensor
* Computer hosting IOT agent
* Azure IOT cloud backend and storage
* Azure web application

As we will see below, this is a lot of moving parts and failure modes!  So we will take it step-by-step.

**Design principles:**
* Leverage cloud as much as possible, keep logic away from the edge
* Use the edge to collect telemetry and act on mechanical parts

The diagram below highlights the various Azure services leveraged to enable automated regulation.

[[/Azure_architecture.png]]


[[/IoT_architecture.png]]

**Multi phases approach:** (always keep in mind that the main goal of the project is to water a garden!)
* Get the mechanics working without electronics
* Turn on the water electrically with a solenoid valve
* Turn the valve on using a computer and actuator (RaspberryPi and relay)
* Turn the valve on using Azure IOT Hub remote command
* Turn the valve on using an Azure function
* Turn the valve on using an Azure application (the button finally!)
* Collect soil moisture data using sensor (resistive analog) and computer (Arduino)
* Send soil moisture data to Azure IOT Hub by interfacing Arduino to RaspberryPi
* Store soil moisture data on Azure cloud (Cosmos DB)
* Plot soil moisture data on Azure application
* Turn the valve on using Azure logic and soil moisture data [TODO]
* The rest (security, failure modes, recovery)