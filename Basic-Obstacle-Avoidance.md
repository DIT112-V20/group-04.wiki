## Description
The Basic Obstacle Avoidance is implemented with the purpose of helping the user avoid obstacles while driving the SmartCar. These requirements are written for a SmartCar that utilizes one sensor in the front. When the sensor is triggered the SmarCar will stop and the user is then able to steer away from the obstacle or find an alternative route.

## Functional Requirements 
- FR1: The SmartCar shall be able to identify an obstacle
  - FR1.1: The SmartCar shall start breaking at a 30 cm distance from the obstacle until fully stopped 
- FR2: The SmartCar shall be able to move forward
- FR3: The SmartCar shall allow the user to navigate the car away from an obstacle

## Non-Functional Requirements 
- NFR1: Obstacle avoidance shall have highest priority when conflicting processes are detected

## Example

The user steers the SmartCar towards an obstacle. The sensor detects the obstacle. The SmartCar starts breaking 30 cm away from the obstacle and stops. The user tries to steer the SmartCar forwards, but the SmartCar remains motionless. The user steers the SmartCar in reverse and is then able to continue navigating the SmartCar.