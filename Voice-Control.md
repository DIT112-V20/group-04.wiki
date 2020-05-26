## Description
The Voice Control feature is implemented in order to allow for touch-free interaction with the SmartCar. The intent is to make it possible to perform the same type of steering done in [Manual Maneuvering](https://github.com/DIT112-V20/group-04/wiki/Manual-Maneuvering), but using voice. The Voice Control feature allows for pre-defined commands to steer the SmartCar. This is upgraded in the feature [Speech Recognition](https://github.com/DIT112-V20/group-04/wiki/Speech-Recognition), where natural language is recognized by the system.

## Functional Requirements 
- FR1: The Android application shall be able to identify pre-specified voice commands
   - FR1.1 The application shall recognise a voice command for every basic maneuver
   - FR1.2 The application shall recognise a voice command for basic speed control 
- FR2: The Android application shall allow the user to select either manual control or voice control
- FR3: The Android application shall display information about the available voice control commands
## Non-Functional Requirements 
- NFR1: The Android application shall recognise commands in English
- NFR2: The Android application shall interpret the voice command within 1 second
- NFR3: When voice commands are enabled, the velocity of the SmartCar shall be at a maximum of 50%

## Example
A medical professional presses a button and the application starts to listen for commands. While the application is listening the user says: "go forward" and within 3 seconds the SmartCar starts moving forward. While the car moves the user presses the voice command button again and says "increase speed" and the SmartCar increases the velocity by a standard amount.