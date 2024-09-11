# Detection of unknown shaped objects

[Back to main](Home)

In my exchange semester at ETH I was working on my master thesis at the Vision for Robotics Lab. Among other topics our group was also part of a collaborative project using a robotic excavator. One challenge which should be solved by the robot excavator was to build walls using natural stones. In my thesis I was working on segmenting piles of stones into individual pieces based on visual data. My restriction was that the segmentation had to be done based on single 2D images in real time. Naturally for such a problem of semantic or instance segmentation a machine learning based approach was chosen. However, as there was no training data available for this type of problem I had to find a solution to create datasets. 

The approach chosen in the end was gathering 2D labeled images based on 3D scene back projection. In a way I was lifting my later restriction for generating the training data offline. Using an available tool to generate 3D point clouds from images, I then annotated the point clouds into individual stones. Next I wrote an occlusion aware back projection algorithm which can generate a mask image for each real image which was used to generate the point cloud. The masks yielded from the projections were already good, but not yet perfect, so I used information from the colour image itself as well as a depth image to refine the initial mask image.

With this dataset both a semantic segmentation and an instance detection NN were trained. The image below shows on example output. For more details feel free to contact me.

![ResNet50](https://github.com/user-attachments/assets/c981cf9c-7c4a-4bbd-978e-78cad5e59389)


