## Description
This feature provides feedback from the application to the user during connection to-/ or steering of the SmartCar. The intent is to make events clear to the end-user, without having to view the screen.

## Functional Requirements
- FR1: Once an obstacle is detected, the Android application shall notify the user.
- FR2: When a connection to the SmartCar could not be established, the Android application shall notify the user.

## Non-Functional Requirements 
- NFR1: The feedback shall be clear and concise

## Example
A medical professional tries to connect to a SmartCar. The phone vibrates and outputs a voice feedback saying "Can not connect to SmartCar". The medical professional turns on the wifi of the phone and tries to connect to the SmartCar again. The phone vibrates and outputs a voice feedback saying "Connected to SmartCar". The application enters manual control and the medcial professional starts steering the SmartCar forwards. The sensor of the SmartCar detects an obstacle. The phone vibrates and outputs a voice feedback saying "Obstacle detected".