# Custom quadcopter

[Back to main](Home)

After working on our mecanum wheeled robot project I got interested with drones, as their means of control work quite analogous to the omnidirectional mecanum wheel robot.

Therefore, I decided to build my own drone. At first I wanted to build it more from scratch using an Arduino as a flight controller, however, after a first two rotor mockup I ditched the idea again. Even with this rather simple control the computational power and critically clock speed of the Arduino was maxed out and I was not confident it could run the fast controls needed to stabilise my quadcopter. Therefore I opted for a dedicated flight control board.


Because it was most accessible to me at that time, I designed the frame from sheet aluminium and aluminum profiles.

![Drone](https://github.com/user-attachments/assets/1ebfbdcc-67e2-4fb6-b667-71e92dcc4e75)

![quadcopter_assembled](https://github.com/user-attachments/assets/2ff8ff40-d2c0-4241-ad90-2bcb3b83b866)


After successful tests where to quadcopter fly stable but felt very stiff, I moved the motors further towards the center of mass. This really made the whole quadcopter react way more snappy.

In hindsight I should not have used my custom quadcopter to learn piloting quadcopters and after a lot of test flights I crashed it, breaking a motor.