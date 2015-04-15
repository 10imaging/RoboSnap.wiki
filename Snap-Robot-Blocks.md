The RoboSnap blocks provide a common interface for the LEGO® based platforms (Ev3, BrickPi) 

####Motion Blocks

There are 2 types of "run motor" blocks.  
![Run Forever](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_forever.png)
 and ![Run Limited](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_limited.png)

The "run motor forever" block will allow you to run one or more motors "forever" until they are stopped with ![Stop Motor](https://github.com/10imaging/wiki_images/blob/master/snap_stop_motor.png).
The "run motor limited" block will run one or more motors until a specified condition is met: time, rotations or position.

The "run motor forever" block allows you to move one or more motors (MA, MB, MC, MD) given a set of speeds.  The speed values range between -100 and 100, where negative numbers move the motor in the reverse direction.  If you specify less speeds than the number of motors, then the last speed will be used for the remaining motors.

![Run Forever](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_forever_ma_mc.png) 
In this example both MA and MC will run at a speed of 50.

![Run Forever](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_forever_ma_mc_3.png)  
![Run Forever](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_forever_ma_mc_2.png)  
In these examples MA will run at 50 and MC will run in the reverse direction at a speed of 20.
 

As mentioned the "run motor limited" has 3 different methods (time, rotations, position) for running one or more motors (MA, MB, MC, MD).  "time" allows you to run the motors for a designated amount of time which is specified in seconds.  The second method, "rotations" allows you to rotate the motor for a specified number of rotations.  For example, 1 will rotate the motor 1 complete rotation and 0.5 will rotate the motor halfway around.  "position" will allow you to move the motor to a specific position.  Position is based on pulses (similar to degrees since there are 360 pulses in 1 rotation).  This is useful if you want to move to a known location.  The ![Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_motor_position.png)  reporter and ![Reset Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_reset_motor_position.png) block are useful when using this method.  As with the "run motor forever" block, the speed value ranges between -100 and 100, where negative numbers move the motor in the reverse direction.  There is an additional parameter called "wait", which will wait until the condition is met before moving on to the next block.  If "wait" is not used then the following block will start before the current block is completed. 

![Run Time](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_time.png)
Runs motors MA and MB at a speed of 30 for 1.5 seconds

![Run Rotations](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_rotations.png)
Runs motor MC in reverse direction at speed 50 for 1 rotation until it completes, then it will run motor MD in the forward direction at a speed of 20 for 1/2 rotation.  Without the "wait" it would start reversing motor MC and then immediately start moving MD.

![Run Position](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_position.png)
Runs motor MC at speed 20 to position 50.

The "stop motor" block is used to stop a motor that is running "forever"

![Stop Motor](https://github.com/10imaging/wiki_images/blob/master/snap_stop_motor.png)  This case stops both motors MA and MD.

The following commands are used with the "run motor position" command.

![Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_motor_position.png)  This is a reporter block which return the current position of a motor.  

![Reset Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_reset_motor_position.png)  This block will reset the value of the current motor position to 0.  

![Position Example](https://github.com/10imaging/wiki_images/blob/master/snap_position_example.png) 
In this example we reset the position of MA to 0, move MA to position 90 (1/4 turn), wait then turn back to position 0.  If we didn't have the "wait" then we would start moving back to 0 before we even go to 90.

#####NOTE:
The Raspberry Pi is less accurate than the EV3 with regards to position.  It does not work well with small positional changes.

####Sensing Blocks

To use the sensor ports on Lego based systems.  First you need to set which sensor is connected to which port (S1, S2, S3, S4) using the "Set Sensor Block"

![Set Sensor command](https://github.com/10imaging/wiki_images/blob/master/set_sensor_to.png)

To get the value of the sensor at that port use

![Get Sensor command](https://github.com/10imaging/wiki_images/blob/master/sensor_value.png)

The following is a list of supported sensors for each platform

![Sensor Table](https://github.com/10imaging/wiki_images/blob/master/SensorTable.png)

#### Sound Blocks

The "beep robot" block will make a beep sound on the robot.  Note that this is only supported on the Ev3.  There are 2 parameters provided - the first will control the duration of the beep in milliseconds (the default is 180ms) and the second parameter is the number of beeps to make (default is 1).

In the first example, we beep the robot 1 time and in the second case, 3 long beeps.

![beep](https://github.com/10imaging/wiki_images/blob/master/snap_beep.png)

![3 beeps](https://github.com/10imaging/wiki_images/blob/master/snap_3_beeps.png)


#### Control Blocks

The robot control block is used internally by the other robot commands to send commands to the robot.  You shouldn't need to use this command directly.

![Broadcast robot command](https://github.com/10imaging/wiki_images/blob/master/snap_broadcast_robot.png)