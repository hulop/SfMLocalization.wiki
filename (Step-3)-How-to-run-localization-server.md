Localization server needs two setting file, "VisionLocalizeServer/config/map.json" and "VisionLocalizeServer/config/user.json". Each file has user configuration and map configuration respectively. You can add new settings by following steps.  

## Add new user configuration to localization server
User configuration (path of camera parameter files) is saved in "VisionLocalizeServer/config/user.json". If you want to add new users, please add new entry to this file. Each user entry have following parameters.

* name : ID of user (This value should be unique)
* k_mat_file : OpenCV camera parameter file in YAML format
* dist_mat_file : OpenCV camera distortion file in YAML format
* scale_image : If you want to shrink image before localization, set this parameter (This value is optional, and should be less than 1.0)

If you use "PyCalibration" project, you will have camera parameter file and camera distortion file in NumPy text format. You can create camera parameter file and camera distortion file in OpenCV YAML format by following command.

```
$ cd <directory where you have camera parameter file (K.txt), and camera distortion file (dist.txt) 
$ python PyReconstructUtils/src/convertNumpyMatTxt2OpenCvMatYAML.py K.txt K.yml K
$ python PyReconstructUtils/src/convertNumpyMatTxt2OpenCvMatYAML.py dist.txt dist.yml dist
```

## Add new map configuration to localization server
Map configuration (path of 3D model files) is saved in "VisionLocalizeServer/config/map.json". If you want to add new maps, please add new entry to this file. Each map entry have following parameters.

* name : ID of map (This value should be unique)
* sfm_data_dir : Directory path where SfM JSON file is located (usually <project directory>/Output/final/Output/SfM/reconstruction/global)
* match_dir : Directory path where feature files are located (usually <project directory>/Output/final/Output/matches)
* a_mat_file : File path where conversion matrix to real world coordinate is saved (usually <project directory>/Ref/Amat.yml)
* structure_ply_file : File path where sparse 3D model in real world coordinate is saved (usually <project directory>/Output/final/Output/SfM/reconstruction/global/colorized_global_structure.ply)
* camera_ply_file : File path where camera trajectories for 3D reconstruction in real world coordinate is saved (usually <project directory>/Output/final/Output/SfM/reconstruction/global/colorized_camera_structure.ply)
* dense_ply_file : File path where dense 3D model in real world coordinate is saved

## Confirm if localization server is set correctly
Please use 3D visualization server to check if map configuration is set correctly. You can use 3D visualization server by following [this](https://github.com/hulop/SfMLocalization/wiki/(Step-4)-How-to-visualize-3D-model).  
After you confirm you can see 3D model, please check localization function is working by sending request to server. You can send localization request by following [this](https://github.com/hulop/SfMLocalization/wiki/(Step-5)-How-to-send-request-to-localization-server).