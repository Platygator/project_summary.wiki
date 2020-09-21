# Autonomous Driving

[Back to main](Home)

Course: Autonomous Robots

This projects goal was to enable a small remote car to drive autonomously on a race track. It needs to stay on the track, hold a distance to other cars or let then pass if they are coming from the right. My part in this project was to detect other cars. I used a ML approach, but since the code was meant to run on a Raspberry Pi, our resources were very limited. Therefore, I chose a singe shot detector, namely YoloV3tiny. The detection worked very reliable, but to bridge frames where there was no detection and to make it more stable I additionally introduced a Kalman filter. I would have liked to switch to an object tracking approach after successful detection to further limit the use of resources, but there was no time left.

Apart from working on this very interesting project, the course required us to follow proper software development. We used Docker images for the different code parts and made them communicate with openDLV (an institute developed communication protocol, comparable to a lightweight ROS). The main reason to use Docker was cross compiling as we had to develop the software for the Raspberry Pi. Furthermore, we had to use git for versioning and set up a CI Pipeline for continuous integration.

This project was written in C++. I had previous knowledge with C++ but only on a very superficial level and this course helped me to get more confident in writing C++ code and compiling.

Some example videos are found here:

[Path following](https://www.youtube.com/watch?v=z5hkflZnpCA)

[Car detection](https://www.youtube.com/watch?v=C6JvfYd1Ykc)

[Car detection with Kalman filter](https://www.youtube.com/watch?v=pLId5WH1GxE)

For a full project report please contact me.

On a last remark, I'd like to mention that this course was meant to be carried out using actual hardware, but since it was taken during the Covid19 pandemic this was not possible. Instead we developed everything in a simulation environment. However, everything should run more or less the same in reality. This has also been tested. Our professor uploaded our software to the actual cars and had them run in the lab. After some fine-tuning of our PIDs the car drove quite good.

[Back to main](Home)