This object supports the normal compliment of Max/Jitter command method/messages like `getattributes, summary, getstate, ...` The dumpout outlet will follow standard conventions through use of standard Max/Jitter APIs.

In addition, this object has the following command method/messages that should be sent to the first inlet.

### Command Methods #

`bang` Causes the Kinect to be queried for any updated data with optional waiting/blocking. After this, matrices and message-based data are output from the outlets as configured using the [attributes](wiki/Attributes).

`open` Initializes and opens a connection to a specific Kinect. If only one Kinect is attached to the computer and no `@idkinect` has been set, then dp.kinect2 defaults to the only attached Kinect. Success/failure is reported at dumpout.

`read` Is supported primarily for compatibility with jit.openni. No XML file is read. Instead, the message is accepted and a result generated to allow for easier migration. Otherwise, its functionality is the same as `open`.

`close` Closes the connection to the currently open Kinect

`getusbidlist` Returns a list of symbols representing unique ID's for all Kinects attached to the computer on dumpout. Use one of these symbols to set the `@idkinect` attribute of a given dp.kinect. At this time, Microsoft only supports one Kinect2 per computer and the only ID value that will be output is `defaultkinectid`. The values returned by this message may change in the future when Microsoft supports more Kinect2 sensors attached to the same computer.

    getusbidlist      <-- sent to the inlet
    usbidlist defaultkinectid      <-- received from the dumpout outlet

`depthtoskel` (deprecated `pixeltoskel`) takes any number of depth pixels (triplet of: x column, y row, z depth value) and transforms them into real-world x,y,z coordinate triplets. The behavior of this message is affected by the values of `@distmeter, @flipx, @align, @position, @quat, @rotate, @rotatexyz, and @scale`. An example:

    depthtoskel 110 85 2.4               <-- one depthmap triplet sent to the inlet
    depthtoskel -0.42012 0.294084 2.4    <-- one x,y,z real-world coordinate triplet received from outlet
    --or--
    depthtoskel 110 85 2.4 380 250 1.5                 <-- multiple depthmap triplets sent to inlet
    depthtoskel -0.42012 0.294084 2.4 1.312 -0.54 1.5  <-- x,y,z coordinate triplets received from outlet

`depthtocolor` takes any number of depth pixels (triplet of: x column, y row, z depth value) from a depthmap and transforms them into color image column, row coordinate pairs. The behavior of this message is affected by the values of `@distmeter, @flipx, and @align`. An example:

    depthtocolor 110 85 2.4    <-- one depthmap triplet sent to the inlet
    depthtocolor 850 105       <-- one column,row colormap coordinate pair received from the outlet
    --or--
    depthtocolor 110 85 2.4 380 250 1.5   <-- multiple depthmap triplets sent to inlet
    depthtocolor 850 105 1450 650         <-- column,row colormap coordinate pairs received from outlet

`skeltodepth` takes any number of real-world points (triplet of: x,y,z) and transforms them into depthmap column, row, depth coordinate triplets. The behavior of this message is affected by the values of `@distmeter, @flipx, @align, @position, @quat, @rotate, @rotatexyz, and @scale`. An example:

    skeltodepth -1.1 0.4 2.4    <-- one real-world x,y,z triplet sent to the inlet
    skeltodepth 150 100 2.4     <-- one column,row,depth depthmap coordinate triplet received from the outlet
    --or--
    skeltodepth -1.1 0.4 2.4 3.1 5.0 3.7   <-- multiple real-world x,y,z triplets sent to inlet
    skeltodepth 150 100 2.4 350 28 3.7     <-- column,row,depth depthmap coord triplets received from outlet

`skeltocolor` takes any number of real-world points (triplet of: x,y,z) and transforms them into colormap column, row coordinate pairs. The behavior of this message is affected by the values of `@distmeter, @flipx, @align, @position, @quat, @rotate, @rotatexyz, and @scale`. An example:

    skeltocolor -1.1 0.4 2.4    <-- one real-world x,y,z triplet sent to the inlet
    skeltocolor 850 105         <-- one column,row colormap coordinate pair received from the outlet
    --or--
    skeltocolor -1.1 0.4 2.4 3.1 5.0 3.7   <-- multiple real-world x,y,z triplets sent to inlet
    skeltocolor 850 105 1450 650           <-- column,row colormap coordinate pairs received from outlet

