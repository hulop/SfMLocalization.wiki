# record videos
Please record videos by walking around places where you want to localize. To create accurate models by HULOP, following points are important.
* Take videos in high resolution (more than 1 mega pixel is better)
* Take videos by faster shutter speed (less blur)
* When you record videos, do not turn to steep

You can use iBeacon signal to make reconstruction faster. We are preparing iPhone application which can record video and iBeacon signal at the same time.

# organizing video folder
Please create the folder in where you want to output 3D model. Following document assumes you create folder in <model project directory path>.  
Please create "Input" folder inside \<model project directory path\>.  
Please copy recorded videos to "Input" folder by following structure. "Input" folder can include multiple videos.  
If you use iBeacon signal, please save iBeacon signal in "csv" folder.
For example, if you build 3D model from 3 different videos, "Input" folders will be like this. 

```
Input
  |- 1
     |   
     |-- inputImg 
     |-- csv
  | 
  |- 2 
     |   
     |-- inputImg
     |-- csv
  | 
  |- 3 
     |-- inputImg
     |-- csv
```

# resize videos
To make 3D reconstruction and localization faster, you should set image size which will give good performance and accuracy. If you record videos in high quality (1920x1080), we recommend to resize images to 75\% size by following commands.  

```
$ mogrify -resize 75% *.jpg
```

# undistort videos
Please undistort input videos before reconstructing 3D models by following steps.

1. Take videos of calibration pattern by using your camera. Use calibration pattern like [this](http://docs.opencv.org/2.4/_downloads/pattern.png).
2. Put images of calibration pattern in the "img" folder of "PyCalibration" project. Please note that if you resize input videos, you should also resize calibration pattern images.
3. Execute following commands. Note that this command will overwrite original images with undistorted images. If you want to keep original images, please save original images in different folder before running this command.
4. Camera parameter files will besaved to "PyCalibration/data/K.txt" and "PyCalibration/data/dist.txt". You need "K.txt" in reconstruction step.

```
$ cd PyCalibration/src
$ python calibrate.py <regular expression pattern for calibration image file paths>
```
