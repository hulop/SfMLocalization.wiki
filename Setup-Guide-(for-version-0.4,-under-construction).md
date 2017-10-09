This page is for future version. New version will use following libraries  
  
openMVG 1.2  
ceres 1.12.0  
Eigen 3.3.1  
  
Compilation is tested with cmake 3.9.2, g++ 5.4.1.  (compile openMVG 1.2 with older cmake will cause problem)
  
***

This page explains how to setup SfMLocalization tools on Ubuntu 14.04.  

# Install dependent software  
1. Install Ubuntu 14.04  
  
2. install dependent Python libraries by following commands  
  
`$ apt-get install python-pip`  
`$ apt-get install python-dev`  
  
`$ pip install numpy`  
  
`$ apt-get install gfortran`  
`$ apt-get install libatlas-base-dev`  
`$ pip install scipy`  
  
`$ apt-get install libfreetype6-dev`  
`$ apt-get install libxft2-dev`  
`$ pip install matplotlib`  
  
# Install OpenCV 3.0  
## setting before install OpenCV 3.0
install prerequisites for viz component by following command  
  
`$ apt-get install libvtk6-dev`
  
install prerequisites for python module by following commands  
  
`$ apt-get install libgtk2.0-dev`  
  
## install OpenCV 3.0
use following commands in the directory where you want to build OpenCV  
  
`$ mkdir -p opencv/bld`  
`$ cd opencv`  
`$ wget https://github.com/Itseez/opencv/archive/3.0.0.zip -O opencv-3.0.0.zip`  
`$ unzip opencv-3.0.0.zip`  
`$ wget https://github.com/Itseez/opencv_contrib/archive/3.0.0.zip -O opencv-contrib-3.0.0.zip`  
`$ unzip opencv-contrib-3.0.0.zip`  
`$ cd bld`  
`$ cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/opt/opencv-3.0.0 -D WITH_VTK=ON -D WITH_OPENMP=ON -D WITH_CUDA=OFF -D OPENCV_EXTRA_MODULES_PATH=/home/ishihara/package/opencv/opencv_contrib-3.0.0/modules /home/ishihara/package/opencv/opencv-3.0.0`  
`$ make -j4`  
`$ sudo make install`  
`$ sudo ldconfig`  

## (Optional step) setting after installing OpenCV 3.0  
disable libdc1394 by following command if you want to suppress warning [(See here for detail)](http://stackoverflow.com/questions/12689304/ctypes-error-libdc1394-error-failed-to-initialize-libdc1394)  
  
`$ sudo ln /dev/null /dev/raw1394`  
  
## (Optional step) install OpenCV 3.2
use following commands in the directory where you want to build OpenCV  
  
`$ mkdir -p opencv/bld`  
`$ cd opencv`  
`$ wget https://github.com/Itseez/opencv/archive/3.2.0.zip -O opencv-3.2.0.zip`  
`$ unzip opencv-3.2.0.zip`  
`$ wget https://github.com/Itseez/opencv_contrib/archive/3.2.0.zip -O opencv-contrib-3.2.0.zip`  
`$ unzip opencv-contrib-3.2.0.zip`  
`$ cd bld`  
`$ /home/tatsuya/opt/cmake/bin/cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/home/tatsuya/opt/opencv-3.2.0 -D WITH_VTK=ON -D WITH_OPENMP=ON -D WITH_CUDA=OFF -D WITH_LAPACK=OFF -D ENABLE_AVX2=OFF -D BUILD_TESTS=OFF -D BUILD_PERF_TESTS=OFF -D OPENCV_EXTRA_MODULES_PATH=/home/tatsuya/package/opencv-3.2.0/opencv_contrib-3.2.0/modules /home/tatsuya/package/opencv-3.2.0/opencv-3.2.0`  
`$ make -j4`  
`$ sudo make install`  
`$ sudo ldconfig`  

## (Optional step) setting after installing OpenCV 3.2  
disable libdc1394 by following command if you want to suppress warning [(See here for detail)](http://stackoverflow.com/questions/12689304/ctypes-error-libdc1394-error-failed-to-initialize-libdc1394)  
  
`$ sudo ln /dev/null /dev/raw1394`  
  
## user settings to use OpenCV 3.0  
add following lines to the file ".bashrc"  
  
`export LD_LIBRARY_PATH=/opt/opencv-3.0.0/lib:$LD_LIBRARY_PATH`  
`export PYTHONPATH=/opt/opencv-3.0.0/lib/python2.7/dist-packages:$PYTHONPATH`  
  
# Install OpenMVG 1.2  
## setting before install OpenMVG 1.2  
install prerequisites by following command  
  
install BLAS & LAPACK  
`$ apt-get install libatlas-base-dev`  
  
install Eigen 3.3.1  
  
`$ cd eigen-3.3.1`  
`$ mkdir build`  
`$ cd build`  
`$ cmake -DCMAKE_INSTALL_PREFIX=/opt/eigen-3.3.1 ../`  
`$ make`  
`$ make install`  
  
Install Ceres by following commands.  
  
`$ mkdir -p ceres/bld`  
`$ cd ceres`  
`$ wget http://ceres-solver.org/ceres-solver-1.12.0.tar.gz`  
`$ tar zxf ceres-solver-1.12.0.tar.gz`  
`$ cd bld`  
  
To use ceres from node.js, open CMakeLists.txt, and add `-fPIC` option to `CMAKE_C_FLAGS` and `CMAKE_CXX_FLAGS` by adding following lines after the line 40.  
  
[original CMakeLists.txt]  
```
PROJECT(CERES C CXX)

# Make CMake aware of the cmake folder for local FindXXX scripts,
# append rather than set in case the user has passed their own
# additional paths via -D.
list(APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")
```
  
[modified CMakeLists.txt]  
```
PROJECT(CERES C CXX)

SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
SET(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fPIC")

# Make CMake aware of the cmake folder for local FindXXX scripts,
# append rather than set in case the user has passed their own
# additional paths via -D.
list(APPEND CMAKE_MODULE_PATH "${CMAKE_SOURCE_DIR}/cmake")
```
  
If you want to use Ceres without LGPL dependency, create Makefile by the steps 1. If you can depend on LGPL software, create Makefile by the steps 2 (SuiteSparse will be used in Ceres).  

1. Do not use SuiteSparse (This is recommended setting. 3D reconstruction will be slower, but there is no dependency on LGPL software.)  
`$ cmake -DSUITESPARSE:BOOL=OFF -DEIGENSPARSE:BOOL=OFF -DCXSPARSE:BOOL=OFF -DGFLAGS:BOOL=OFF -DMINIGLOG:BOOL=ON -DCMAKE_BUILD_TYPE=Release -DEIGEN_INCLUDE_DIR=/opt/eigen-3.3.1/include/eigen3 ../ceres-solver-1.12.0`  
  
2. Use SuiteSparse (3D reconstruction will be faster. If you use SuiteSparse, please add library dependency "-lcholmod" for our C++ Eclipse projects by yourself.)  
`$ apt-get install libsuitesparse-dev`  
`$ cmake -DSUITESPARSE:BOOL=ON -DEIGENSPARSE:BOOL=OFF -DCXSPARSE:BOOL=OFF -DGFLAGS:BOOL=OFF -DMINIGLOG:BOOL=ON -DCMAKE_BUILD_TYPE=Release -DEIGEN_INCLUDE_DIR=/opt/eigen-3.3.1/include/eigen3 ../ceres-solver-1.12.0`  
  
After you create Makefile, please type following commands.  
`$ make -j4`  
`$ make test`  
`$ sudo make install`  
  
Install Graphviz (not required, but OpenMVG will show warnings in reconstruction step if you dot have)  
  
`$ apt-get install graphviz`

## install OpenMVG 1.2
use following commands in the directory where you want to build OpenMVG  
  
(use this to get specific version, v1.2)  
`$ git clone -b v1.2 --recursive https://github.com/openMVG/openMVG.git`  
  
To make OpenMVG work with Node.js, you need to modify build setting. Open the file "openMVG/src/CMakeLists.txt" by text editor, and add option "-fPIC" to 118th line, and 119th line.  
  
[original CMakeLists.txt]  
```
IF (UNIX AND NOT OpenMVG_BUILD_COVERAGE)  
  SET(CMAKE_C_FLAGS_RELEASE "-O3")  
  SET(CMAKE_CXX_FLAGS_RELEASE "-O3")  
ENDIF ()  
```
  
[modified CMakeLists.txt]  
```
IF (UNIX AND NOT OpenMVG_BUILD_COVERAGE)  
  SET(CMAKE_C_FLAGS_RELEASE "-O3 -fPIC")  
  SET(CMAKE_CXX_FLAGS_RELEASE "-O3 -fPIC")  
ENDIF ()  
```
  
After modifying "openMVG/src/CMakeLists.txt", start build by following steps.  
  
`$ mkdir openMVG_Build`  
`$ cd openMVG_Build`  
`$ export OpenCV_DIR=/opt/opencv-3.0.0/share/OpenCV`  
`$ /opt/cmake-3.9.2/bin/cmake -DCMAKE_BUILD_TYPE=Release -DOpenMVG_BUILD_TESTS:BOOL=ON -DOpenMVG_BUILD_EXAMPLES:BOOL=ON -DCERES_EIGEN_VERSION="3.3.1" -DEIGEN_INCLUDE_DIR_HINTS:STRING="/opt/eigen-3.3.1/include/eigen3/" -DCERES_DIR_HINTS="/usr/local" -DOpenMVG_USE_OPENCV=ON -DOpenMVG_USE_OCVSIFT:BOOL=ON -DCMAKE_INSTALL_PREFIX="/opt/openMVG-1.2" . ../openMVG/src/`  
`$ make -j4`  
`$ make test`  
`$ sudo make install`  
  
## setting after install openMVG 1.2
You will find the file "/usr/local/share/openMVG/sensor_width_camera_database.txt". Copy this file as "cameraGenerated.txt" by following command.  
  
`$ sudo cp /usr/local/share/openMVG/sensor_width_camera_database.txt /usr/local/share/openMVG/cameraGenerated.txt`  
  
# Build SfMLocalization tools
## Setup environment
Download and intall Eclipse IDE for C/C++ Developers from [here](https://www.eclipse.org/downloads/).  
  
After installing Eclipse, install PyDev Eclipse plugin from the menu "Help"->"Eclipse Marketplace". You can search by inputting "PyDev". (not mandatory, but useful for python project)   
  
Install Eclipse web development plugin from the menu "Help"->"Install New Software". Select your Eclipse update site, and select "Web, XML, Java EE and OSGi Enterprise Development". (not mandatory, but useful for visualization project)  
  
Install Node.js Eclipse plugin from the menu "Help"->"Eclipse Marketplace". You can search by inputting "Nodeclipse". (not mandatory, but useful for localization server project)  
  
Install MeshLab (not mandatory, but useful to see the result)  
  
`$ apt-get install meshlab`
  
Check out code from [here](https://github.com/hulop/SfMLocalization).  
  
**Caution.** Please note that you should have all projects in your Eclipse workspace. If you have only links to projects in your workspace, build process will fail.  
  
## Build C++ projects (when using Eclipse)
Build following C++ projects from Eclipse  
  
* ExtFeatAndMatch
* OpenMVG_BA
* OpenMVGLocalization_AKAZE
* OpenMVGLocalization_AKAZE_BeaconMatch
* TrainBoW
  
**Caution.** Before compiling following project, please change all projects to "Release" mode by following steps.  
1. right click the project on Eclipse  
2. select right click menu "Properties"  
3. select "C/C++ Build" and click "Manage Configurations". Set Active for "Release" configuration.  
4. If you find "Release" folder and executable file in "Release" folder after building project, project setting is successfully changed to "Release" mode.  

## Build C++ projects (when using cmake)
Type following command from console

`$ export OpenCV_DIR=<directory where OpenCVConfig.cmake is installed>`  
`$ export Ceres_DIR=<directory where CeresConfig.cmake is installed>`  
`$ export OpenMVG_DIR=<directory where openMVG is installed>`  
`$ cd SfMLocalization`  
`$ mkdir build`  
`$ cd build`  
`$ cmake -DEIGEN_INCLUDE_DIR=/opt/eigen-3.3.1/include/eigen3 ../`  
`$ make`  

## Setup Python environment
Open the folder "PyVisionLocalizeCommon/src/hulo_transform", and replace transromations.py from the file in following URL.  
http://www.lfd.uci.edu/~gohlke/code/transformations.py  
  
Set PYTHONPATH for "PyVisionLocalizeCommon/src".  
If you checkout the code to "/home/ishihara/workspace", please add following line to your .bashrc.  
  
export PYTHONPATH=/home/ishihara/workspace/PyVisionLocalizeCommon/src:/home/ishihara/workspace/PyVisionLocalizeBeaconCommon/src:$PYTHONPATH  
  
Open "PyVisionLocalizeCommon/src/hulo_param/ReconstructParam.py" by editor, and modify the parameter "WORKSPACE_DIR" for your path.  
  
# Setup visualization server
Please set up visualization server by following steps.

1. Install Apache Tomcat (version 7 is tested). You can install by downloading archive and extracting it anywhere you want to install (for example, /opt/apache-tomcat-7.0.64).  
2. Check out the "Visualize3D" project to you Eclipse workspace.  
3. Download compressed jquery library 1.x, and copy it to the folder "jquery" in "Visualize3D" project. Folder structure will be following.  

```
Visualize3D/WebContent/jquery/jquery.min.js
```

4. Download three.js library and copy "build/three.min.js", "examples/js", "examples/fonts" to the folder "three" in "Visualize3D" project. Folder structure will be following.  

```
Visualize3D/WebContent/three/three.min.js
Visualize3D/WebContent/three/fonts
Visualize3D/WebContent/three/js
```

5. Add Tomcat server to you Eclipse workspace.  
6. Add application "Visualize3D" project to your server setting

Please confirm you can run visualization server by running Tomcat from Eclipse.  
  
# Setup localization server
Install Node.js by following command.  
  
`$ apt-get install nodejs npm`  
  
Create Alias of nodejs command (gyp expects the command "node"). Detail is [here](http://stackoverflow.com/questions/18130164/nodejs-vs-node-on-ubuntu-12-04)
  
`$ sudo ln -s /usr/bin/nodejs /usr/bin/node`  
  
Select "package.json" in "VisionLocalizeServer" projectect, and select right click menu "Run As"->"npm install". This will install dependent packages in "node_modules" of "VisionLocalizeServer".  
  
Move to the "VisionLocalizeServer" by command prompt window, and type following command.  
  
`$ node-gyp clean configure build`  
  
Type following command in "VisionLocalizeServer" folder to confirm if you can run server.  
If you have map configuration and user configuration file, the localization server will run.  
  
`$ node app.js`  