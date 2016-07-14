### Tutorials
* [Viewing a Depthmap (beginner)](https://github.com/diablodale/dp.kinect2/wiki/Tutorials#viewing-a-depthmap)
* [Skeleton Joints (intermediate)](https://github.com/diablodale/dp.kinect2/wiki/Tutorials-~-Skeleton-Joints#skeleton-joints)

## Viewing a Depthmap

This tutorial will teach you a simple way to view a depthmap from your Kinect. A depthmap is an image that represents the distance to surfaces as seen from your Kinect sensor. Below we will display this depthmap as a monochrome image.

1. Create a new blank patch
2. Create a dp.kinect2 object in your patch with the arguments `@depthmap 1 @type float32`. This instructs the dp.kinect2 object to output a depthmap and to use 32-bit floating point values in that depthmap.
3. You should not have any red errors in your Max console window. You can view this console window using the Windows menu on the toolbar or pressing control+m. If you have errors, please refer to those errors and the [setup guide](https://github.com/diablodale/dp.kinect2/wiki#setup-guide).
4. Like many objects in Max, dp.kinect2 requires you to `bang` it to receive data from it. If you are not familiar with this, please visit the jitter tutorials that come with Max.
5. Create a toggle object.
6. Create a qmetro object with the argument `33`. This instructs the qmetro to output a bang every 33 milliseconds (1/30th of a second). Why this interval? Because, the native framerate of the Kinect sensor is 1/30th of a second.
7. Connect the outlet of the toggle to the inlet of the qmetro.
8. Connect the output of the qmetro to the inlet of the dp.kinect2 object.
9. Create a message object and make its message `open`.
10. Connect the output of the message object to the inlet of the dp.kinect2 object. The open message is needed to start/open a connection to your Kinect sensor.
11. Create a jit.pwindow object.
12. Connect the first outlet of the dp.kinect2 to the inlet of the jit.pwindow object. There are six outlets on dp.kinect2; each for a different type of data. We will only use the first one in this tutorial.
13. Your patch should look similar to this  
![](https://cloud.githubusercontent.com/assets/679350/16730372/dc1a14da-4772-11e6-809f-c1f92c1b4957.png)
14. Lock your patch to make it easier to interact.
15. Click the open message. Click the toggle to turn it on. You should not have any red errors in your Max console window.

Congratulations! You should now see a depthmap in the jit.pwindow.  
![](https://cloud.githubusercontent.com/assets/679350/16730371/dbed9e5a-4772-11e6-981d-461d1010f9ad.png)

The jit.pwindow expects to receive a grey scale image matrix with values ranging from 0.0 to 1.0. We used arguments on dp.kinect2 to specify floating point values in the matrix output. Those values are distance from the sensor, in meters, for every pixel. You might see a lot of white in the image. That is because the distance of those pixels from the Kinect sensor is 1.0 meters *or greater*. It is likely the sensor can view a wall behind you. That wall is probably more than one meter away from the sensor. Therefore, all those pixels have values that are greater than 1.0 (meters) and are shown as white in the jit.window. 

However...what if we want to more clearly view all the depth in the jit.pwindow? The answer is to scale the data. The jit.window wants values from 0.0 to 1.0. The Kinect sensor can view depth up to 8.0 meters. Therefore, we need to scale the dp.kinect2 data from 8.0 down to 1.0. We can use jit.op for this.

jit.op applies a math operation to every cell in the matrix it receives. We want it to multiply by 0.125. This is because 1.0/8.0 = 0.125.

16. Unlock your patch.
17. Create a jit.op object with arguments `@op * @val 0.125`.
18. Delete the connection between the dp.kinect2 object and the jit.pwindow.
19. Connect the first outlet of dp.kinect2 to the inlet of jit.op.
20. Connect the outlet of jit.op to the inlet of jit.pwindow.

Good work! You should now see a new depthmap with a wider range of grey for the distance.  
![](https://cloud.githubusercontent.com/assets/679350/16730369/dbc2df26-4772-11e6-80b1-25070b960832.png)

If you want to learn more, please see the help file included with the new v1.1 release of dp.kinect2. Each section tab of the help file includes comments at key locations of the patch. You can also read the [reference documentation](https://github.com/diablodale/dp.kinect2/wiki).