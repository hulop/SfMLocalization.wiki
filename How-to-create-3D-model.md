# reconstruct 3D model from videos
Please prepare videos in \<project directory path\>, and camera parameter file in \<camera parameter file path\>.
You can create 3D model by following commands.  
The camera parameter file will be automatically created after you undistort images in "PyCalibration/data/K.txt".

```
$ cd PyReconstruct/src
$ python reconstructGraph.py <project directory path> -k <camera parameter file path> --bow
```