# reconstruct 3D model from videos
Please prepare videos in \<project directory path\>, and camera parameter file in \<camera parameter file path\>.  Read [this document](https://github.com/hulop/SfMLocalization/wiki/(Step-1)-How-to-prepare-data) about how to prepare videos. 

You can create 3D model by following commands.  
The camera parameter file will be automatically created in "PyCalibration/data/K.txt" after you undistort images.  
We recommend to use the option "--bow". It will make reconstruction step faster.

```
$ cd PyReconstruct/src
$ python reconstructGraph.py <project directory path> -k <camera parameter file path> --bow
```
  
The final output model will be saved to "\<project directory path\>/Output/final/Output/SfM/reconstruction/global/sfm_data.json". The visualization result will be saved to "\<project directory path\>/Output/final/Output/SfM/reconstruction/global/colorized.ply".

**Caution.** You cannot move reconstructed files to different directory as it is. Output "sfm_data.json" has hard coded path. If you want to move reconstructed files to different directory, please use following command.  
  
```
$ python PyReconstructUtils/src/changeRootPathInOutputJson.py <input sfm_data.json> <output sfm_data.json> <directory path where input images are located>
```
  
# convert coordinate of 3D model to real world coordinate
You can convert 3D model to real world coordinate by the steps of (i) or (ii). (i) will be easier in many cases.

## (i) Input coordinates of 3D points in created model
Create the folder "Ref" in \<project directory path\>.
Type following command to launch the application to input coordinates of 3D points.  
**Caution.** Following items are important when inputing reference points  
* Use right hand coordinate
* Input 3D coordinate for more than 4 points (10 points will be enough)
* You should include points which have different X, Y, Z values. Do not select points which are distributed in the same plane (For example, if all Y values of reference points are same, it will cause problem). Also, it will be better if inputted points are far away each other in real world coordinate.
  
```
python PyReconstructUtils/src/sfmCoordinateEditor.py <sfm data file> <reference points json file>
```
  
After you create reference points json file, type following command to create conversion matrix for real world coordinate.  
If you add "--reduce-points" option, sfm data file will be smaller and the localization performance will be improved. Note that once you use this option, sfm data file will be modified and you cannot use the same reference points file. Original sfm data file will be automatically saved as "sfm_data_b4rp.json".  
  
```
$ python PyEvaluateAccuracy/src/localizeGlobalCoordinateRefPoint.py <project directory path> <matches directory path> <sfm data directory path>
```
  
## (ii) Input images which you know the real world coordinate of camera position
Create the folder "Ref" in \<project directory path\>, and put images and text file which has real world coordinate for each image.  
  
```
Ref
 |
 |--- inputImg
 |
 |--- refcoor.txt
```
  
# Create dense 3D model (Optional step)
OpenMVG provides function to convert SfM result to the file format for dense reconstruction software.
You can create dense 3D models by using MVE, etc., but this is not required step for localization. 
To Create dense 3D model, please refer to OpenMVG web site.
  
After you create dense 3D model, you can convert dense 3D model to real world coordinate by following command. Please make sure you have ASCII PLY file. Binary PLY file is not supported by this command.  
  
```
python PyReconstructUtils/src/transformPlyToGlobalCoordinate.py <Input ASCII PLY file path> <Matrix file to convert real world coordinate> <Output ASCII PLY file path> 
```