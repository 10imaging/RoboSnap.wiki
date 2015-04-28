At this point you should have loaded the Basic example from the Import menu.  If not, go to the [Snap! Instructions](https://github.com/10Imaging/RoboSnap/wiki/Snap!-Instructions).  The Basic application allows you to manually control the robot with the arrow keys.  You can also take a picture with the "p" key, detect an object with the "o" key, and take a picture of a colored shape with the "s" key.    Note that you should connect the right wheel to MA and the left wheel to MD.
This is what the Basic application should look like

![Basic](https://github.com/10imaging/wiki_images/blob/master/Basic.png)

* The first step is **EXTREMELY IMPORTANT**.  You must set the "robot" variable for the rest of the blocks to work.

![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_1.png)

In this case we are doing this once when the Flag is pressed at startup.
We set the robot variable to robo.local ![robot local](https://github.com/10imaging/wiki_images/blob/master/snap_robot_local.png)or to the IP address you determined when setting up bluetooth - for example 192.168.2.3 ![robot ipaddr](https://github.com/10imaging/wiki_images/blob/master/snap_robot_ip_address.png).  If you don't know the IP address, go back to the [setup](https://github.com/10Imaging/RoboSnap/wiki)

We also set the speed variable so that we can use it throughout the rest of the program.

* Next we set up the control of the motors.

![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_2.png)  Up arrow moves motors MA and MD forward by setting to the speed value, which we set to 15 in the previous step.

![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_3.png) Down arrow moves motors MA and MD backward by setting them to 0-speed which is -15 in this case.

![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_4.png) The right arrow key moves to the right by stopping the left motor MD and only setting the right motor MA to the speed value of 15.

![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_5.png) The left arrow key moves to the left by stopping the right motor MA and only setting the left motor MD to the speed value of 15.

* The next section provides examples on how to use the RoboSnap camera.  Remember that RoboSnap should already be plugged into the USB slot before starting your robot. For Ev3 see [instructions](https://github.com/10Imaging/RoboSnap/wiki/Snap!-Instructions#3--using-robosnap-with-your-ev3)if you haven't plugged in your camera on startup 

![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_6.png)
![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_7.png)
![Basic](https://github.com/10imaging/wiki_images/blob/master/basic_8.png)


Exercises:

1- Try increasing the speed of the robot

* by increasing the number from 15
* Use keys to increase the value of speed by 1 and decrease by 1

2- ex



