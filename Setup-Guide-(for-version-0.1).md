# Install dependent software  
1. Install Ubuntu 14.04  
  
2. install dependent Python libraries by following commands  
  
`$ apt-get install python-pip`  
`$ apt-get install python-dev`  
  
`$ pip install numpy`  
  
`$ apt-get intall gfortran`  
`$ apt-get install libatlas-base-dev`  
`$ pip install scipy`  
  
`$ apt-get install libfreetype6-dev`  
`$ apt-get install libxft2-dev`  
`$ pip install matplotlib`  
  
`$ apt-get install libyajl-dev`  
`$ pip install yajl` (Caution, Do not install yajl-py)  

# Install OpenCV 3.0  
## setting before install OpenCV 3.0
install prerequisites for viz component by following command  
  
`$ apt-get install libvtk6-dev`
  
install prerequisites for python module by following commands  
  
`$ pip install numpy`  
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
`$ make -j5`  
`$ sudo make install`  
`$ sudo ldconfig`  

## setting after installing OpenCV 3.0  
disable libdc1394 by following command if you want to suppress warning [(See here for detail)](http://stackoverflow.com/questions/12689304/ctypes-error-libdc1394-error-failed-to-initialize-libdc1394)  
  
`$ sudo ln /dev/null /dev/raw1394`  
  
## user settings to use OpenCV 3.0  
add following lines to the file ".bashrc"  
  
`export LD_LIBRARY_PATH=/opt/opencv-3.0.0/lib:$LD_LIBRARY_PATH`  
`export PYTHONPATH=/opt/opencv-3.0.0/lib/python2.7/dist-packages:$PYTHON_PATH`  
  
