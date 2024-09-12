# Learning for Robotic Manipulation

Course: Humanoid Robotics

[Back to main](Home)

The idea is to use a very simple robotic arm provided by the institute and make it pick up an object. However, the control of the arm is learned with linear genetic programing. The object detection and pose estimation is done using classical computer vision techniques. Additionally, since the movement of the robot cannot be accurately controlled and measured, the position of the gripper itself is also visually detected. My part in this project was mainly setting up the camera and writing an algorithm to detect the gripper and the object. Further I was be responsible for structuring the project's codebase and provide the code base for the linear genetic programming algorithm to my teammates.

[Video of training sequence](https://www.youtube.com/watch?v=I2QZsKkqrrU)

<img width="1680" alt="hubert_coordinates" src="https://github.com/user-attachments/assets/0c99119c-0028-41cd-bc08-de244697acc5">

In the image one can see all detected markers as well as the center of the gripper visualised by the turquoise point and the center of the object to be grabbed by a pink point. The marker on the platform is the world coordinate system. Note that not all markers must be visible to calculate the center points.

This project is available publicly [here](https://github.com/Platygator/visually-supervised-learning-for-robotic-manipulation)