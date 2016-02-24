# reconstruct 3D model from videos
Please prepare videos in \<project directory path\>, and camera parameter file in \<camera parameter file path\>.
You can create 3D model by following commands.

```
$ cd PyReconstruct/src
$ python reconstructGraph.py <project directory path> -k <camera parameter file path> --bow
```