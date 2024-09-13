# Automated positioning of an omnidirectional robotic platform

[Back to main](Home)

This project was completed together with two other mechanical engineering students at the Laboratory for Machine Tools and Production Engineering.

As part of their research into flexible assembly lines we tackled the problem of automated positioning of a moving platform in such an environment. Because the space where the platform operates is limited we decided to use mecanum wheels to give our robot omnidirectional movement which keeps maneuvering space minimal. The robot is driven by simple brushed DC motors which are connected to the wheels via timing belts with a transmission that favours torque over speed. The wheel shaft itself was 3D printed.

The position information of the robot was retrieved from a Nikon iGPS system with two receivers attached to the robot. Additionally the robot had ultrasonic sensors on all sides for basic collision avoidance.

The heart of the robot was a Raspberry Pi which provided the main computing power for the control algorithm. Additionally, it received the position information for the iGPS System wirelessly via TCPIP and communicated drive commands to an Arduino via serial. The Arduino would then drive the wheels accordingly.

The control algorithm was a standard PID control which was written in python.

![Mecanum Bot](https://github.com/user-attachments/assets/78b354f8-2f28-4191-a5e0-28c2b2305a5c)


Unfortunately I don't seem to have a video of the autonomous movement, but only with a remote controlled test [here](https://youtu.be/HCNcL4JoyJY).

Our remote control was a "custom" model:

![remote_control](https://github.com/user-attachments/assets/c84ca18a-dabd-4f32-9911-23ffeeeef973)

For a full report (in German) please contact me.