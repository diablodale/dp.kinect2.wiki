dp.kinect2 exposes the functionality of the Microsoft Kinect for Windows v2 sensor to the [Max](http://cycling74.com/) patching environment. Below you will find the system requirements, setup guide, and reference documentation.

Strongly recommended sources of additional learning and documentation include
* Max tutorials. This core knowledge on sending messages and manipulating Jitter matricies is essential. You can find the tutorials under the Help menu in Max.
* Microsoft [Kinect v2 programming guide](http://msdn.microsoft.com/en-us/library/dn772637.aspx). This guide is still in development by Microsoft and is regularly updated. This and the [Kinect v1 programming guide](http://msdn.microsoft.com/en-us/library/hh855348.aspx) teach you about the coordinate system for the Kinect, depth maps and their range, skeletal tracking, facial recognition, and much more.
* The demo patch included with dp.kinect2. This demo patch demonstrates simple and quick usage of dp.kinect2. You can also find advanced usage in the subpatch.

###Setup Guide#
1. Verify your computer satisfies [Microsoft's hardware and operating system requirements](https://msdn.microsoft.com/en-us/library/dn782036.aspx).
2. Install [Cycling74 Max 6.x (32 or 64-bit)](http://cycling74.com/downloads/) or newer.
3. Install [Kinect for Windows SDK 2.x](http://www.microsoft.com/en-us/download/details.aspx?id=44561) or the Kinect v2 runtime.
4. Plug your Kinect for Windows v2 sensor into a USB 3.0 port. Please do not plug any other USB devices into the same USB 3.0 controller because the Microsoft Kinect v2 drivers need a lot of bandwidth.
5. Download dp.kinect2 from http://hidale.com/shop/dp-kinect2/#download. Open the ZIP archive.
6. Place all files from this ZIP archive into a common directory.
7. To use (optional) face tracking...  
Download the [face model ZIP file](http://hidale.com/shop/dp-kinect2/#download). Open the ZIP archive.  
Place all files from this ZIP archive into the same directory as the dp.kinect2 external.  
For a 64-bit setup, that means dp.kinect2.mxe64, Kinect20.Face.x64.dll, and NuiDatabase\ will all be in the same folder.
8. Next, you must register dp.kinect2.

###Register dp.kinect2#
1. Open the dp.kinect2 patch from the ZIP archive.
2. When you were [granted access](http://hidale.com/shop/dp-kinect2/) to the limited beta, you received two emails; one with your unique registration name and another with your registration key. You need both of these.
3. Register dp.kinect2 by entering your registration name in the top text box, clicking the register button, and choosing your registration key file.
![3 Steps to Register](https://hidale.com/wp-content/uploads/2014/08/how_register.png)

###Major Features#
* Image, depth, and IR sensor output in several formats
* User identification, location, and occlusion
* Skeleton joint tracking with orientations
* Body properties (basic hand tracking, lean, body restriction)
* Point clouds
* Data available in native Max route format or OSC
* Data filtering, smoothing, rotation to gravity, synchronization
* Accelerometer readings
* Sound position/location
* Basic face tracking including pose, rotation, translation, bounding box, and key 2D points
* Face properties like happy, wearing glasses, eye closed, mouth open, engaged, looking away, and more
* HD Face tracking animation/shape units, 3D model, HD 3D points, skin/hair color.
* Speech recognition
* Two levels of error messages to aid in debugging
* Output is compatible with the output of dp.kinect and jit.openni to aid in migration

###Terms of Use, Licensing, Conditions, and Warranty#
dp.kinect2 terms of use, licensing, conditions, and warranty are at http://hidale.com/terms/.

###Recent Changes#
v0.35 enabled HD face tracking, 3D face models, animination/shape units, skin/hair color  
v0.34 multiple patcher support, better Kinect Studio support, perf optimizations  
v0.32 added speech recognition, audio to tracked body correlation, some optimizations  
v0.31.1 optimized face tracking code, workaround for Kinect20.Face.DLL crash on exit  
v0.29 added face tracking animation units, basic face 2D points  
v0.28 fixed registration issue that occurred on some active directory computers  

###Compatibility with dp.kinect##
The output of the external is nearly compatible with dp.kinect and benefits from the new v2 sensor's higher resolution. Still, there are some known differences:
* The size of the output matrices can not be changed on the Kinect 2. If you set matrix size attributes on dp.kinect2, it will ignore them. If you must have the original matrix sizes of dp.kinect, you can resize or crop the output matrices using jit.matrix or other matrix operators. Otherwise, the sizes are:  
depthmap, IR, playermap, pointcloud = 512x424  
colormap = 1920x1080
* When the IR (infrared) output is set to the long type with `@irtype=1`, these values will range from 0&rarr;65535. This is different than the 0&rarr;1023 range of dp.kinect. This wider range is due to the increased precision and fidelity of the Kinect v2 sensor. If you must have the original 0&rarr;1023 range, you can use jit.op, jit.expr, or other matrix operators to scale the values in the matrix output. Please note the IR data bug (described above) that Microsoft has not fixed.
* There are only quaternion hierarchical orientation values available (no absolute, no matrix) and they do not rotate by gravity using `@rotatemethod=2`. This may change if enough customers ask for other formats.
* The face tracking pose `scale` value is always 1.0 _until_ you enable `@facesuau=1` or `@face3dmodel` output. When either is enabled, the `scale` value will be updated.
* The face tracking pose `translation` coordinate values is always the same as the head skeleton joint _until_ you enable `@facesuau` or `@face3dmodel` output. When either is enabled, the `translation` coordinate will be further refined to be a more exact head pivot point to use with 3D face modeling.
* Face 2D points compatible with both dp.kinect and dp.kinect2 are limited to `@face2dpoints=2`.This provides the [basic five 2D alignment](http://msdn.microsoft.com/en-us/library/microsoft.kinect.face.facepointtype.aspx) points of: left eye, right eye, nose, left mouth corner, and right mouth corner.
* Face animation units (AU) on the Kinect v2 are different than Kinect v1. There are now [17 AUs and they have different meanings](http://msdn.microsoft.com/en-us/library/microsoft.kinect.face.faceshapeanimations.aspx). At this time, only `@facesuau=2` is supported.
* The `@soundinfo` attribute is only updated when dp.kinect2 is banged. This is different than dp.kinect which constantly updated the attribute.
* The `@sync` attribute is not available in dp.kinect2. All frames are sync'd by Microsoft as described in the Known Issues section.
* Microsoft does not support control of the IR emitter or color camera parameters (exposure, white balance, etc.). Therefore, these parameters are not present on dp.kinect2.
* Near or seated mode selection is no longer needed by the Kinect v2 sensor. It works in all scenarios. Therefore, these parameters are not available on dp.kinect2.
* Kinect v2 does not have a tilt motor within itself. Therefore, the `@elevation` attribute will only output the basic elevation relative to the horizon.
* The following esoteric parameters are not available on dp.kinect2: `@gravsmooth, @facerate, @sensorrate`

###Known Issues, Limitations, Report Problems#
* With stress testing using a repeating Kinect Studio clip, a bug in the Kinect 2.0 runtime from Microsoft was found when HD face tracking features are used. A private thread in their runtime accesses memory which is unavailable causing a crash in the runtime. The issue was escalated to Microsoft and they reproduced it. They have no fix at this time. It is possible that the crash will not be seen in real-world usage. I recommend solid testing of any solutions that use HD face tracking to ensure stability.
* All frames are synced by the Microsoft drivers. Out of sync or delayed frames are likely due to Microsoft limitations. Microsoft made a design decision to keep frames in sync even if it must drop the framerate to 15fps for the color camera to have enough light and therefore penalize the depth/body/ir/other frames. There is no workaround and therefore the `@sync` parameter is not available on dp.kinect2.
* Microsoft has intentionally degraded the IR data. Intense IR regions do not linearly increase in v2.0 builds 1407 and higher _including the final release_. Instead, it over saturates, uses half the intensity bit range, and the data is poor. A bug has been logged with Microsoft in [private forum](http://social.msdn.microsoft.com/Forums/en-US/b2417c26-d2da-4286-9580-2a587aae816f/ir-frames-significantly-degraded-bad-values-in-previews-1407-and-1408?forum=k4wv2devpreview) and [public forum](https://social.msdn.microsoft.com/Forums/en-US/64aad451-2339-49bf-8c18-fe31b63da97f/ir-data-degraded-only-12-values-in-possible-range-being-utilized-leading-to-poor-image?forum=kinectv2sdk). They have acknowledged this is their issue. The problem does not exist in 1406 or earlier releases of the Kinectv2 SDK/runtime. There is no workaround.
* Microsoft's driver for the Kinect v2 does not dependably report the existence or absence of a Kinect. This is a known Microsoft issue reported in the [private forum](http://social.msdn.microsoft.com/Forums/en-US/fe7d68b3-7051-478f-a4c8-6c4605d42c9e/how-to-determine-whether-k4w2-is-connected?forum=k4wv2devpreview) and [public forum](https://social.msdn.microsoft.com/Forums/en-US/9bd79fb6-39de-44d0-8cb9-166d513fe2bc/ikinectsensor-getisavailable-method-fails?forum=kinectv2sdk). Therefore, you can "open" a Kinect even when one isn't plugged in. Or the driver might report there is no Kinect even though there is one plugged in. The result is sometimes the "open" will fail. Or you will get a successful open yet get repeatedly the last known data (which could be zeros). If you set @unique=1, then no data will be output.
* When you create a dp.kinect2 object in Max, it is possible you receive an error message saying you are missing the Microsoft Visual C++ 2013 Runtime. If you do receive this error, easily download and install the needed package from http://www.microsoft.com/en-us/download/details.aspx?id=40784
* If you experience bugs or failures with dp.kinect2, please research past issues at  https://github.com/diablodale/dp.kinect2/issues. If you still do not find a solution to your issue, please open a new issue.

##Reference Documentation#

###Messages Supported#
`bang` Causes the Kinect to be queried for any updated data with optional waiting/blocking. After this, matrices and message-based data are output from the outlets as configured using the [attributes](wiki/Attributes).

`open` Initializes and opens a connection to a specific Kinect. If only one Kinect is attached to the computer and no `@idkinect` has been set, then dp.kinect2 defaults to the only attached Kinect. Success/failure is reported at dumpout.

`read` Is supported primarily for compatibility with jit.openni. No XML file is read. Instead, the message is accepted and a result generated to allow for easier migration. Otherwise, its functionality is the same as `open`.

`close` Closes the connection to the currently open Kinect

`getusbidlist` Returns a list of symbols representing unique ID's for all Kinects attached to the computer on dumpout. Use one of these symbols to set the `@idkinect` attribute of a given dp.kinect. At this time, Microsoft only supports one Kinect2 per computer and the only ID value that will be output is `defaultkinectid`. The values returned by this message may change in the future when Microsoft supports more Kinect2 sensors attached to the same computer.

    getusbidlist      <-- sent to the inlet
    usbidlist defaultkinectid      <-- received from the dumpout outlet

`pixeltoskel` Takes a series of three numbers representing a depth pixel (x column, y row, z depth value) from a depthmap and transforms it into a real world (skeleton space) x, y, z coordinates. The behavior of this message is affected by the values of `@distmeter` and `@flipx`. An example:

    pixeltoskel 110 85 2.4    <-- sent to the inlet
    pixeltoskel -0.42012 0.294084 2.4    <-- received from the outlet

This object also supports the normal compliment of Max/Jitter messages to set/query attributes, get a summary via dumpout, etc. Its dumpout output will follow standard conventions through use of standard Max/Jitter APIs.

###Special Dumpout Messages#
With the Kinect v1 and dp.kinect, some messages were automatically generated and output simultaneously from the dumpout outlets of all dp.kinects created in Max. In dp.kinect2, those messages `newkinect` and `lostkinect` are not implemented due to unreliability in the Microsoft APIs for detecting plugged/unplugged sensors.

###dp.kinect2 unique features#

**Face Properties**  
`@faceprop=1` (previously @faces=1) will enable output of [face properties](http://msdn.microsoft.com/en-us/library/dn782034.aspx#ID4EID) that provide information about the appearance or state of a user's face and the confidence of that result. The results and confidence may vary. You may need to filter or smooth them. This output may be moved into a separate attribute to optimize resources before the final release.

    OSC below (max route friendly @skeletonformat=1 is also supported)
    --------------------------------------------------------------------    
    /face/id/property result confidence

* `id` is a long integer matching a tracked skeleton
* `property` is a string representing one of the eight [face properties](http://msdn.microsoft.com/en-us/library/dn782034.aspx#ID4EID) tracked
* `result` is an integer (0=false, 1=true) representing the detected state of the property
* `confidence` is a floating point number representing the confidence result. The value is [0.0, 0.5, 1.0] with 1.0 indicating the highest confidence

For example:
* `/face/2/happy 1 1.0` face on skeleton 2 expresses happiness and Kinect is very confident
* `/face/2/happy 1 0.5` face on skeleton 2 may express happiness and Kinect is only somewhat confident
* `/face/2/happy 0 1.0` face on skeleton 2 does not express happiness and Kinect is very confident
* `/face/2/lefteyeclosed 1 1.0` face on skeleton 2 has the left eye closed and Kinect is very confident
* `/face/2/lefteyeclosed 0 1.0` face on skeleton 2 has the left eye open and Kinect is very confident
* `/face/2/lookingaway 1 1.0` face on skeleton 2 is looking away and Kinect is very confident
* `/face/2/lookingaway 1 0.5` face on skeleton 2 is probably partially looking away and Kinect is only somewhat confident

**Body Properties**  
`@bodyprop=1` (previously @trait) will enable output of body properties: restricted, handstate, and lean. These properties provide information about the appearance or state of a tracked body and the confidence of that result. The results and confidence may vary. You may need to filter or smooth them. Note, `@flipx` does not affect the lean values.

    OSC below (max route friendly @skeletonformat=1 is also supported)
    --------------------------------------------------------------------    
    /restricted/id isrestricted confidence
    /handstate/id/left thehandstate confidence
    /handstate/id/right state confidence
    /lean/id lean_x lean_y confidence

* `id` is a long integer matching a tracked skeleton
* `isrestricted` is an integer (0=false, 1=true) representing if the body is restricted from a full range of motion
* `thehandstate` is a string representing one of the five [hand states](http://msdn.microsoft.com/en-us/library/dn799273#ID4EOC) of: unknown, nottracked, open, closed, lasso
* `lean_x` and `lean_y` are floats representing [left, right, forward, and backward leaning](http://msdn.microsoft.com/en-us/library/dn785526.aspx) of the body. The values range between -1.0 (left or back) and 1.0 (right or front) in both directions, where 1.0 roughly corresponds to 45 degrees of lean.
* `confidence` is a floating point number representing the confidence result. The value is [0.0, 0.5, 1.0] with 1.0 indicating the highest confidence

For example:
* `/restricted/2 1 1.0` skeleton 2 appears restricted from full motion and Kinect is very confident
* `/handstate/2/left open 1.0` left hand on skeleton 2 appears to be open and Kinect is very confident
* `/handstate/2/right lasso 0.5` right hand on skeleton 2 appears to be a lasso and Kinect is only somewhat confident
* `/lean/2 0.2 0.3 1.0` skeleton 2 is leaning slightly right, slightly forward, and Kinect is very confident
* `/lean/2 -0.5 0.0 0.5` skeleton 2 is leaning left and Kinect is only somewhat confident

**Animation Units (AU) and Shape Units (SU)**  
`@facesuau` enables Animation unit (AU) and Shape Unit (SU) output. There are three values: 0=disabled, 1=Kinectv1 AU/SU, 2=Kinectv2 AU/SU. The output format is the same with dp.kinect and dp.kinect2. _However_, the meaning of the v1 and v2 AU/SUs are different. [v1 is documented](https://github.com/diablodale/dp.kinect/wiki/Message-based-Data#face-tracking) with dp.kinect.  Microsoft did not make the Kinect v2 backwards compatible wit v1 and they did not follow the Candide-3 face model. The model with the Kinect v2 and therefore with dp.kinect2 is a Microsoft proprietary model. At this time, there is only brief Microsoft documentation:
* [Animation Units for Kinect v2](http://msdn.microsoft.com/en-us/library/microsoft.kinect.face.faceshapeanimations.aspx)
* [Shape Units for Kinect v2](http://msdn.microsoft.com/en-us/library/microsoft.kinect.face.faceshapedeformations.aspx)

**Animation Unit (AU) smoothing**  
`@facesuausmooth` are five floats representing a holt double smoothing algorithm. This is the same smoothing algorithm that is applied to the joints with `@smoothing`. The default is no AU smoothing `0.0 0.0 0.0 0.0 0.0`. The [five floating point parameters are listed in order by MSDN](http://msdn.microsoft.com/en-us/library/jj131024.aspx).

**Face Model 2D points**  
`@face2dpoints` Enables output of 2D points in color camera coordinate space that describe the face. It is one of the following values: 0=disabled, 1=Kinect v1 detailed points, 2=Kinect v2 basic points, 3=Kinect v2 detailed points. At this time, [1=Kinect v1 points](https://github.com/diablodale/dp.kinect/wiki/Message-based-Data#face-tracking) are not available on dp.kinect2. Only values 2 and 3 are available.

* 2: Kinect v2 basic points are the (x,y) coordinates of [these basic face points](http://msdn.microsoft.com/en-us/library/microsoft.kinect.face.facepointtype.aspx) listed in the same order.  
* 3: Kinect v2 detailed points are the (x,y) coordinates of [these defailed face points](http://msdn.microsoft.com/en-us/library/microsoft.kinect.face.highdetailfacepoints.aspx) listed in the same order.

**Sound Correlation to Tracked Bodies**  
`@soundinfooutput=2` will additionally output a message indicating a correlation between heard sound and tracked bodies. You must also have `@skeleton` enabled. This new message will list all tracked bodies which the Kinect calculates are correlated with the heard sound. You might use this information to determine who is engaging with the Kinect or who is speaking.

    OSC below (max route friendly @skeletonformat=1 is also supported)  
    --------------------------------------------------------------------    
    /soundbodies BodyID1 BodyID2 BodyID3 ...

* `BodyIDx...` are integers which indicate tracked bodies which are correlated with the heard sound

For example:
* `/soundbodies 4` tracked body #4 is correlated with the heard sound
* `/soundbodies 3 1` tracked bodies #3 and #1 are correlated with the heard sound
* `/soundbodies 1 2 3 4 5 6` tracked bodies #1, #2, #3, #4, #5, and #6 are correlated with the heard sound

###Attributes#
Attributes are now [documented on their own page](wiki/Attributes).

###Depth, Color, IR, Playermap, Point Cloud#
Depthmap, color image, infrared image, playermap, and point cloud data (all matrix-based) are now [documented on their own page](wiki/Matrix-Based-Data).

###Skeleton Position, Joints, Face tracking, Sound Info, Speech Recognition, and Other Data#
User position, skeleton joints, face tracking, sound information, speech recognition, floor identification, and all other message-based data of this nature are now [documented on their own page](wiki/Message-based-Data).
