## Description
The purpose of the Wifi Connectivity feature is to let the user connect to a SmartCar over wi-fi. When a connection is established the application can send commands to the SmartCar and receive output.

## Functional Requirements 
- FR1: The Android application shall be able to establish a connection to the SmartCar
- FR1.2: The connection shall be established by using local domain names 
- FR2: The Android application shall be able to send commands to the SmartCar
- FR3: The Android application shall be able to receive output from the SmartCar


## Non-Functional Requirements 
- NFR1: The process of connecting to the car should be done within 30 seconds
- NFR2: The latency should not exceed 500ms

## Example
A medical professional starts the app and lands on the page that loads searches for pre set local domain names that are specified on the SmartCar. The user then selects a smartcar from the list and and presses the connect button which establishes a connection between the application and the SmartCar. From the manual control mode the user sends a command to the smartcar to move forward. The smartcar stops when an obstacle is detected and sends back a response that an obstacle was detected.