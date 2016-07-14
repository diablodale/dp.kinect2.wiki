dp.kinect2 exposes the functionality of the Microsoft Kinect for Windows v2 sensor to the [Max](http://cycling74.com/) patching environment. Below you will find the system requirements, setup guide, and reference documentation.

###Setup Guide#
1. Verify [Microsoft's hardware and operating system requirements](https://dev.windows.com/en-us/kinect/hardware-setup). You will need the 64-bit version of Windows 8.1 or newer.
2. Install [Cycling74 Max 6.x (32 or 64-bit)](http://cycling74.com/downloads/) or newer.
3. Install [Kinect v2.x Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=44559).
4. Install [Microsoft Visual C++ 2015 Redistributable Update 3](https://www.microsoft.com/en-us/download/details.aspx?id=52982). Be sure to install the 32 or 64-bit version (or both) to match your Max platform version.
5. Plug your Kinect for Windows v2 sensor into a USB 3.0 port. Please do not plug any other USB devices into the same USB 3.0 controller because the Microsoft Kinect v2 drivers need all the bandwidth.
6. Download dp.kinect2 from http://hidale.com/shop/dp-kinect2/#download.
7. Open the ZIP archive and move the whole `dp.kinect2` folder into your `home directory -> Max/Max7 -> Packages` folder.
8. To use (optional) face tracking, download the [face model ZIP file](http://hidale.com/shop/dp-kinect2/#download) and follow the instructions found in the `dp.kinect2\support` folder.
9. To use (optional) speech recognition...  
Install the [Microsoft Speech Platform v11 Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=27225)  
Install the [Kinect for Windows 2.0 Language Packs](https://www.microsoft.com/en-us/download/details.aspx?id=43662) for your needed languages. (Microsoft already installed English.)
10. Next, you must register dp.kinect2.

###Register dp.kinect2#
1. Open the dp.kinect2 patch from the ZIP archive.
2. If you want a 14-day trial test period for dp.kinect2, you can use the registration name "trial" without the quotes and the trial.dpreg registration key from the ZIP archive. If you [purchased a license](http://hidale.com/shop/dp-kinect2/) for dp.kinect2, please use the registration name and key you were provided.
3. Register dp.kinect2 by entering your registration name in the top text box, clicking the register button, and choosing your registration key file.
![3 Steps to Register](https://cloud.githubusercontent.com/assets/679350/16730276/546e61c6-4772-11e6-86a7-3aa1718b7595.png)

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
v1.0.1 production release, no longer beta  
v0.36 fixed occasional @translate issue on joints and pointcloud  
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
* Microsoft does not support control of the IR emitter, color camera processing, or audio processing. Therefore, the following parameters are not present on dp.kinect2: `iremitter, autoexposure, autowhitebalance, backlight, brightness, contrast, exposure, frameinterval, gain, gamma, hue, powerfreq, saturation, sharpness, whitebalance, autogain, echocancel`.
* Kinect v2 sensor works in all seated, near, and far situations while also having a 0.5 - 8 meter range. Therefore, these parameters are not available on dp.kinect2: `@seated, @nearmode, @depthrange`.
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

Strongly recommended sources of additional learning and documentation include
* Max tutorials. This core knowledge on sending messages and manipulating Jitter matricies is essential. You can find the tutorials under the Help menu in Max.
* Microsoft [Kinect v2 programming guide](http://msdn.microsoft.com/en-us/library/dn772637.aspx). This guide is still in development by Microsoft and is regularly updated. This and the [Kinect v1 programming guide](http://msdn.microsoft.com/en-us/library/hh855348.aspx) teach you about the coordinate system for the Kinect, depth maps and their range, skeletal tracking, facial recognition, and much more.
* The help file included with dp.kinect2. This help file includes many simple examples using dp.kinect2. It also link to online tutorials and documentation.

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

###Attributes#
Attributes are now [documented on their own page](wiki/Attributes).

###Depth, Color, IR, Playermap, Point Cloud#
Depthmap, color image, infrared image, playermap, and point cloud data (all matrix-based) are now [documented on their own page](wiki/Matrix-Based-Data).

###Skeleton Position, Joints, Face tracking, Sound Info, Speech Recognition, and Other Data#
User position, skeleton joints, face tracking, sound information, speech recognition, floor identification, and all other message-based data of this nature are now [documented on their own page](wiki/Message-based-Data).

###Standalone Application and Collectives
Standalone applications can be created with dp.kinect2. All standard features of dp.kinect2 will work. If you use the optional face features, you will need to copy the Kinect20.Face.xxx.dll and the NuiDatabase folder into the support subfolder of your application.

Collectives can also be created and all standard features will work. Max 6 and Max 7 have a limitation; the optional files needed for face tracking can not be directly included within the collective file. I have created a workaround in dp.kinect v1.1. In addition, you must copy the Kinect20.Face.xxx.dll and the NuiDatabase folder into the same directory as the collective.

Please remember that your license for dp.kinect2 is only for one computer. You or your customers will need to purchase additional licenses for each computer on which your standalone or collective runs.