### Tutorials
* [Viewing a Depthmap (beginner)](https://github.com/diablodale/dp.kinect2/wiki/Tutorials#viewing-a-depthmap)
* [Skeleton Joints (intermediate)](https://github.com/diablodale/dp.kinect2/wiki/Tutorials-~-Skeleton-Joints#skeleton-joints)

## Skeleton Joints

This tutorial will teach you how to get the real-world x, y, z position of your left hand relative to the Kinect sensor.

1. Create a new blank patch
2. Create a dp.kinect2 object in your patch with the arguments `@skeleton 1 @skeletonformat 1`. This instructs the dp.kinect2 object to output joint locations and to use a native Max message format for that data. OSC format data is also supported and is the default for backwards compatibility.
3. You should not have any red errors in your Max console window. You can view this console window using the Windows menu on the toolbar or pressing control+m. If you have errors, please refer to those errors and the [setup guide](https://github.com/diablodale/dp.kinect2/wiki#setup-guide).
4. Like many objects in Max, dp.kinect2 requires you to `bang` it to receive data from it. If you are not familiar with this, please visit the jitter tutorials that come with Max.
5. Create a toggle object.
6. Create a qmetro object with the argument `33`. This instructs the qmetro to output a bang every 33 milliseconds (1/30th of a second). Why this interval? Because, the native framerate of the Kinect sensor is 1/30th of a second.
7. Connect the outlet of the toggle to the inlet of the qmetro.
8. Connect the output of the qmetro to the inlet of the dp.kinect2 object.
9. Create a message object and make its message `open`.
10. Connect the output of the message object to the inlet of the dp.kinect2 object. The open message is needed to start/open a connection to your Kinect sensor.
11. Create a route object with the argument `skel`. dp.kinect2 can output many messages to provide you with the data you request. The messages with joint locations start with `skel`.
12. Connect the fifth outlet of dp.kinect2 to the first inlet of route.
13. Create a zl object with the arguments `slice 1`. The zl object has many features; see the Max documentation to learn about it. We will use it to slice off and ignore the numeric id associated with all the data for a person. We do not need the id for this tutorial.
14. Connect the first outlet of route to the first inlet of zl.
15. Create another route object with the argument `l_hand`. This route object will be used to isolate and only pass the message for the left hand. If you prefer, you can use `r_hand` for your right hand.
16. Connect the second outlet of zl to the first inlet of this new route object.
17. Create a message object. This will be used to display the location of your left hand.
18. Connect the first outlet of route to the second inlet of the message object. This second inlet will display whatever message you send it.
19. Your patch should look similar to this  
![](https://cloud.githubusercontent.com/assets/679350/16741945/e25013e4-47a5-11e6-891c-e4cdbe917c4a.png)
20. Lock your patch to make it easier to interact.
21. Click the open message. Click the toggle to turn it on. You should not have any red errors in your Max console window.

Stand in front of the sensor and move your hand. Congratulations! You should now see the real-world x, y, z position of your hand in meters relative to the Kinect sensor. In the below picture, the hand is 0.26 meters to the left of the sensor, 0.37 meters above the sensor, and 1.15 meters in front of the sensor.  
![](https://cloud.githubusercontent.com/assets/679350/16741947/e255c46a-47a5-11e6-9ecf-8db88dcd9fc7.png)

Look closely. There is a fourth number being output in that message. In the picture above it is `1.`. This last number represents the confidence in the x, y, z values. The confidence can range from 0.0 to 1.0. A value of 1.0 is a very high confidence in the position values. A confidence of 0.5 is a good guess at the position values. By default, dp.kinect2 will provide you all data with a confidence of 0.5 or higher. You can change this with the `@posconfidence` attribute. If you change it to 1.0, then dp.kinect2 would only send you the very high confidence data and filter out the rest.

Lets have some fun with colors. We will change this patch to control the hue and luminance of a panel using only your hand.

22. Unlock your patch.
23. Delete the message box at the bottom.
24. Create a zl object with the arguments `slice 2`.
25. Connect the first outlet of route to the first inlet of this zl object. This will slice the x, y, z, confidence message so that we only have the x and y values.
26. Create a message object with the arguments `hsl $1 1. $2`.
27. Create a swatch object.
28. Create a prepend object with the argument `bgcolor`.
29. Create a panel object.
30. Connect zl -> message -> swatch -> prepend -> panel.
31. Your patch should look similar to this  
![](https://cloud.githubusercontent.com/assets/679350/16741946/e2528908-47a5-11e6-9ef5-6bce4cd7c97e.png)
32. If you need to, lock your patch to open the Kinect sensor and turn on the qmetro.

Fantastic! You should now be able to change the color of the panel starting with your hand directly in front of the sensor and moving it up one meter and to the right one meter.

In steps 3-10 directly above, we use the x and y values to create a new message starting with `hsl`. The swatch object understands this as hue, saturation, and luminance. The swatch object will show you a circle representing the current color and then send that color out its first outlet. We then prepend `bgcolor` to that message which can then be understood by the panel object.

If you want to learn more, please see the help file included with the new v1.1 release of dp.kinect2. Each section tab of the help file includes comments at key locations of the patch. You can also read the [reference documentation](https://github.com/diablodale/dp.kinect2/wiki).