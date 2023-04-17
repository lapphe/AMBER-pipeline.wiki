We recommend installing deeplabcut and SimBA in different anaconda environments as these software programs have different dependency requirements. 
This workflow has been tested on Windows 11. 
# Deeplabcut
Our models were generated with deeplabcut version 2.3.0, but should be compatible with newer versions. 
Please follow the instructions for installing deeplabcut provided on their [installation documentation page](https://deeplabcut.github.io/DeepLabCut/docs/installation.html). 
We recommend testing new installations using the deeplabcut [test script.](https://www.youtube.com/watch?v=IOWtKn3l33s&themeRefresh=1)
***
# SimBA
Behavioral classifiers were generated using SimBA version 1.31.2, have been successfully testing in SimBA 1.55.6, and should work with newer versions as well. Please follow the [SimBA installation guide.](https://github.com/sgoldenlab/simba/blob/master/docs/installation.md)
 <br> 
      _Note: with SimBA version 1.55.6, please also run_
       `pip install numba==0.52.0`
       _after SimBA installation_
<br>
### Install the lsq-ellipse package
The AMBER custom feature extraction script uses functions from the lsq-ellipse package. This package is not automatically added during SimBA installation, so it needs to be installed separately in the SimBA environment. 
<br> To do this, activate the SimBA anaconda environment <br>
    e.g. `conda activate simbaenv`
   <br>
    Then install the lsq-ellipse package: 
   <br> `pip install lsq-ellipse`

***

# Download AMBER scripts
1.The pose estimation models and scripts required for the AMBER pipeline can be found in this github repository and on our [OSF repository](https://osf.io/e3dyc/). You should download all scripts as a zip file or by cloning the repository. <br>
`git clone https://github.com/lapphe/AMBER-pipeline.git`
<br>
![git download small](https://user-images.githubusercontent.com/53009913/232549974-0763b7c2-0af1-4b00-8d5c-d7372131be60.png)
<br>
<br>
2. You will need to update the AMBER SimBA project config file to reflect the specific location of the project files on your computer. To do this, find the project_config.ini file located in AMBER-pipeline/SimBA_AMBER_project/project_folder/.
<br>
<br>
3.Double click to open the file in a text editor. The **project_path **(line 2) and **model_dir** (line 8) need to be updated to reflect the current location. 
<br>
For example, if the AMBER-pipeline folder is located on your Desktop, changing the path might look similar to the image below:
<br>

![simba config small](https://user-images.githubusercontent.com/53009913/232550858-fe426eba-d5cf-428c-bc09-418431817cfe.png)
<br>
<br>
4.The behavioral classifiers are large files and cannot be stored on github. Please download them from our [OSF repository](https://osf.io/e3dyc/). 
<br> 
![OSF download small](https://user-images.githubusercontent.com/53009913/232550321-32c23eca-334e-4c9e-a762-39e07590a962.png)
<br>
<br>
5. Unzip/extract the behavior model files (e.g. using 7 zip)
<br>
<br>
6. Move the behavior classification models to the “models” folder in AMBER-pipeline/SimBA_AMBER_project/models. This is inside the directory cloned from the AMBER github repository




