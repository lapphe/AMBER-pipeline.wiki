# Behavior classification in SimBA
_Before starting, make sure you have followed the installation instructions for downloading the behavior classifiers from OSF, installing the lsq-ellipse package, and installing numba._ <br>
Behavior descriptions can be found on the [behavior annotations information](https://github.com/lapphe/AMBER-pipeline/wiki/Behavior-annotation-information) page.

### Open the AMBER SimBA project folder
<br>

1)Start the SimBA conda environment and open simba <br>
`conda activate simbaenv` <br>
`simba` <br>
<br>
2) Load the SimBA_AMBER_project using the SimBA GUI. The project config file is found in _AMBER-pipeline/SimBA_AMBER_project/project_folder/project_config.ini_. From here, you can follow the SimBA user [guide for analyzing new videos](https://github.com/sgoldenlab/simba/blob/master/docs/Scenario2.md). Below is a quick outline of the steps. <br>
<br>
3) **Import your Videos** <br>
<br>
4) **Import your joined pose estimation csv files** (found in the “AMBER_joined_pose_estimation” folder). <br>
<br>
5) **Set video parameters:** As described in the Video recording section, we used the know distance of the food hopper, which is positioned about halfway of the depth of the cage (see images on under Video Recording). As a side-view recording, distances calculated will not be accurate since the actual distance varies depending on the location of the animal in the cage. <br>
<br>
6)**Outlier correction:** We recommend skipping outlier correction because this step relies on body-length distance across all frames to perform these calculations, which is influenced by the dramatic differences in body length when the dam is near the front versus back of the cage.
(don’t forget to actually tell SimBA to skip this!) <br>
<br>
7)**Extract features:** Use the customize AMBER feature extraction script for feature extraction. This script is located in AMBER-pipline/SimBA_AMBER_project/AMBER_feature_extraction/amber_feature_extraction.py<br>
![extract features](https://user-images.githubusercontent.com/53009913/232091989-cd38972c-6d97-4248-b5c8-2384bc7938e5.png)
<br>
_Note: This step can take a long time for long videos. The convex hull and back ellipse fitting calculations take a particularly long time, but are among the most important features for several behavioral classifiers.  We are working on updating the script to make the calculations faster._ <br.
<br>
<br>
8)**Run the machine models:**
It’s a good idea to [validate the provided models on your videos](https://github.com/sgoldenlab/simba/blob/master/docs/validation_tutorial.md) on your videos* and determine a good discrimination threshold for each classifier before running the models on all of your videos. <br>
<br>
**To analyze all of your videos:** Find the models (they were moved to _AMBER-pipline/SimBA_AMBER_project/models_ during set up) and then enter the discrimination threshold and minimum bout length for analysis. Click “Run models”. <br>
<br>
<br>
Congratulations, you now have maternal behavior annotations! 
<br>
SimBA provides several other tools for post-classification analysis and [visualizations](https://github.com/sgoldenlab/simba/blob/master/docs/visualizations_tutorial.md) that can be used with your data.





 
