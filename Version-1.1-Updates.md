# dp.kinect2 Version 1.1 Updates
Below is supplemental documentation for the v1.1 updates to dp.kinect2. You can download version 1.1 from https://hidale.com/shop/dp-kinect2/

* dp.kinect comes in a Max package for easy install and better integration into Max
* A help file which provides example patches for typical usage, tips, documentation, and links to download optional features.
* Changes to improve frame rates and lag time while reducing CPU usage. Testing on a quad-core laptop in a Max patch that displayed the depth and color data resulted in total CPU usage of only 5-7%.
* Additional color pixel formats (7 total) to integrate more easily into OpenGL. See `@colormap` and `@colortype`.
* High-performance and accurate color conversions; using your modern CPU's multiprocessing capabilities.
* Alignment of depth -> color. This will create HD 1920x1080 upscaled depth, infrared, playermap, and pointcloud data which is aligned to the HD color data. You could use this to create colored pointclouds, HD depth renderings, identifying objects in both infrared and visual light spectrum, etc. See `@align`.
* Pointcloud output can be a 3 (xyz) or 4 (xyzw) plane matrix. See `@pointcloud`.
* jit.anim.node support. This allows dp.kinect2 data to be controlled and transformed by any jit.anim.node hierarchy. You could use this to reposition all Kinect data in real-world coordinates, manually adjust the Kinect's data due to mounting on a wall or floor, or coordinate data from multiple sensors into a single coordinate space. See `@anim` or connect a jit.anim.node to the inlet of dp.kinect2.
* Max transformation attributes for all dp.kinect2 data like `@position, @scale, @quat, @rotatexyz, and @rotate`.
* You can now combine `@rotatemethod=gravity` with transformation attributes and jit.anim.node support.
* Reduced jitter for face tracking, hand tracking, and joints
* Face models can now be output as matrices. See `@face3dmodel`.
* New joint orientations (total 4) and a bug fix.
* Pointcloud can now be flipped on the X axis.
* Filtering any combination of all Kinect data, in all pixels formats, by visible bodies (aka playerid) is now possible using `@depthonlyplayers`.
* `pixeltoskel` message now uses all align, position, scale, and rotation choices.
* Added support to output face bounding box and 2D face points in depth coordinate space (previously was only in color coordinate space). See face's `boundsdepth` and `points2ddepth` messages.
