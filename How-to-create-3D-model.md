# reconstruct 3D model from videos
Please prepare videos in \<project directory path\>, and camera parameter file in \<camera parameter file path\>.
You can create 3D model by following commands.  
The camera parameter file will be automatically created after you undistort images in "PyCalibration/data/K.txt".

```
$ cd PyReconstruct/src
$ python reconstructGraph.py <project directory path> -k <camera parameter file path> --bow
```

# convert coordinate of 3D model to real world coordinate
You can convert 3D model to real world coordinate by the steps of (i) or (ii). (i) will be easier in many cases.

## (i) Input coordinates of 3D points in created model

Type following command to create conversion matrix for real world coordinate.
```
python PyEvaluateAccuracy/src/localizeGlobalCoordinateRefPoint.py \<project directory path\> \<matches directory path\> \<sfm data directory path\>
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
You can create dense 3D model by following step, but this is not required for localization.  
OpenMVG provides function to export data for MVE.  
Please input sfm data file before converting global coordinate. (Use sfm_data.json, and do not use sfm_data_global.json)
```
openMVG_main_openMVG2MVE2 -i \<sfm data file\> -o \<output directory path\>
```
