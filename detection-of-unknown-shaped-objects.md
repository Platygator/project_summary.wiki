# Detection of unknown shaped objects

[Back to main](Home)

In my exchange semester at ETH I was working on my master thesis at the Vision for Robotics Lab. Among other topics our group was also part of different institutes working with a robotic excavator. One challenge which should be solved by the robot excavator was to build walls using natural stones. In my thesis I was working on segmenting piles of stones into individual pieces based on visual data. One restriction was that the segmentation had to be done based on single 2D images. Naturally for such a problem of semantic segmentation a machine learning based approach was chosen. However, as there was no training data available for this type of problem.


Surely the results of the outcome could have been improved with more attention to the machine learning component, but this work was mainly focusing on the novel approach of gathering 2D labeled images based on a 3D scene back projection.