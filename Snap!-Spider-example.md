The Spider application is an example of the robot chasing an object (in this case an orange hex bug spider) autonomously. Here's the [video](http://youtu.be/EJ5XRbW2JBM).

The application expects the right wheel to be connected to MA and the left wheel to MD and of course RoboSnap should be plugged into the USB slot.

Load the Spider application manually through the import menu or just click [here](http://snap.berkeley.edu/snapsource/snap.html#cloud:Username=robosnap&ProjectName=spider).  This is what the Spider application should look like.

![Basic](https://github.com/10imaging/wiki_images/blob/master/Spider.png)

#####1. The first step is **EXTREMELY IMPORTANT**.  You must set the "robot" variable to the IP address or the hostname of the robot for the rest of the blocks to work.

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_1.png)

#####2.  Initialize the variables
* HALT is used to stop the robot
* speed is the overall speed and right_speed and left_speed are specific to each motor
* stop_count is used to count how long the robot is stopped
* stopped is used to tell whether the robot is currently stopped

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_2.png)

#####3.  Repeat loop until HALT is true (when space is pressed) then stop motors

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_3.png)

Get any orange object (spider)
![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_4.png)


![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_10.png)
In this case we don't see the spider.  Check if we are stopped for less than 2 counts, if so then back up and increase stop_count (we only want to back up twice)

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_7.png)

We don't see the spider and either we aren't stopped or we stopped and backed up and still couldn't see the spider.  Reset the stop_count, stop the motors and beep twice to say we are lost.  We will search for the spider by turning in the direction we last saw the spider using the last_x variable.

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_8.png)

Check if spider is too close (the y value of the object is less than -40).  If it is then stop the robot and beep once.  Save the last_x value.  If we aren't already stopped then back up and set the stop_count to 1.  We back up because we are too close to the spider to see it.

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_5.png)

In this case we can see the spider (w is not equal to 0) and we aren't too close. Calculate the left and right speed based on how far to the left or right the spider is and move the robot.  We save the last_x value and we aren't stopped.

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_6.png)

#####3.  Use the space bar to stop the robot

![Basic](https://github.com/10imaging/wiki_images/blob/master/spider_9.png)

####Exercises:

#####1. Use another moving colored object to follow

#####2.  Try different types of beeps.  Make them short and long.

#####3. Try increasing the speed, the hex spider moves rather slow so we are using a slow default speed of 8

#####4.  Try taking a picture of the robot as you are chasing it.






