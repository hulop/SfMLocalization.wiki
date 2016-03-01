Localization server needs two setting file, "VisionLocalizeServer/config/map.json" and "VisionLocalizeServer/config/user.json". Each file has user configuration and map configuration respectively. You can add new settings by following steps.  

## Add new user configuration to localization server
User configuration (path of camera parameter files) is saved in "VisionLocalizeServer/config/user.json". If you want to add new users, please add new entry to this file. "user.json". Each user entry have following parameters.

* name : ID of user (This value should be unique)
* k_mat_file : OpenCV camera parameter file in YAML format
* dist_mat_file : OpenCV camera distortion file in YAML format
* scale_image : If you want to shrink image before localization, set this parameter (This value is optional, and should be less than 1.0)

If you use "PyCalibration" project, you will have camera parameter file and camera distortion file in NumPy text format. You can create camera parameter file and camera distortion file in OpenCV YAML format by following command.


## Add new map configuration to localization server


