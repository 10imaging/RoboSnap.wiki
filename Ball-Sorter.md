The Ball Sorter application is an example of a robot which picks up a red ball and puts it into a red container and then picks up a blue ball and puts it in a blue container, all autonomously.  Here's the [video](https://www.youtube.com/watch?v=fTZFlQ9uTUc).

The application expects the right wheel to be connected to Motor B and the left wheel to Motor C.  An Infrared sensor should be connected to sensor port S1.

The robot start out between the balls and the containers with the balls to the left of the robot and the containers on the right.

Here's what it should look like

![Ball_Sorter](https://github.com/10imaging/wiki_images/blob/master/ball_sorter.jpg)

Load the ball_sorter application manually through the import menu or just click [here](http://snap.berkeley.edu/snapsource/snap.html#cloud:Username=robosnap&ProjectName=ball_sorter).  This is what the ball_sorter application should look like.

![Ball Sorter](https://github.com/10imaging/wiki_images/blob/master/ball_sorter.png)

#####1. The first step is **EXTREMELY IMPORTANT**.  You must set the "robot" variable to the IP address or the hostname of the robot for the rest of the blocks to work.

![sorter](https://github.com/10imaging/wiki_images/blob/master/sorter_1.png)

#####2.  Initialize the variables
* The INFRARED sensor should be connected to sensor port S1
* speed is the overall speed and is initialized to 8 in this case

![sorter](https://github.com/10imaging/wiki_images/blob/master/sorter_2.png)

#####2.  Get a ball and drop it
We have created some high level blocks to get and drop the balls.  So this makes it really simple to 
understand the flow of the application.

![sorter](https://github.com/10imaging/wiki_images/blob/master/sorter_3.png)

Now let's see what these high level blocks do.

#####3.  Get ball block
Here's the entire block - yes there is a lot to it, but we'll break it down.

![get_ball](https://github.com/10imaging/wiki_images/blob/master/get_ball.png)


######3.1  Get ball - Initialize variables

* Initialize right_speed and left_speed to 0.  These are the speeds that will be used for the right and left motors.
* "tracking" means that we have found the ball and are moving towards it.  We initialize this to false.

![get_ball](https://github.com/10imaging/wiki_images/blob/master/get_ball_1.png)

######3.2  Get ball - Initialize positions

* Open up the arms

![get_ball](https://github.com/10imaging/wiki_images/blob/master/get_ball_2.png)

* Turn the robot to the left where the balls are

![get_ball](https://github.com/10imaging/wiki_images/blob/master/get_ball_3.png)

######3.3  Get ball - Main loop to look for the ball

* We will look for the ball until we are close enough to grab it.  The value of 10 was determined by experimentation.  Note that if you have other objects in the area this could detect those objects instead of the ball.  In this case we are assuming only the balls and containers are in the arena.

![get_ball](https://github.com/10imaging/wiki_images/blob/master/get_ball_4.png)

* try looking 

####Exercises:

#####1. Try dropping the red ball in the blue container and the blue ball in the red container

#####2. Try different colors

#####3. Try taking a picture of the ball before you grab it

#####4. Switch the location of the balls and the containers.



