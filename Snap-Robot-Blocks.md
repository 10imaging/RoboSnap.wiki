The RoboSnap blocks provide a common interface for the LEGO® based platforms (Ev3, BrickPi) 

####Motion Blocks

The "run motor" block allows you to move one or more motors (MA, MB, MC, MD) given a speed and a method.  The speed ranges between -100 and 100, where negative numbers move the motor in the reverse direction.  There are 4 methods for running the motor.  "forever" turns the motor on until it is stopped with the ![Stop Motor](https://github.com/10imaging/wiki_images/blob/master/snap_stop_motor.png) or other "run motor" command.  "time" allows you to run the motor for a designated amount of time which is specified in seconds.  The third method, "rotations" allows you to rotate the motor for a specified number of rotations.  For example, 1 will rotate the motor 1 complete rotation and 0.5 will rotate the motor halfway around.  "position" will allow you to move the motor to a specific position.  Position is based on pulses (similar to degrees since there are 360 pulses in 1 rotation).  This is useful if you want to move to a known location.  The ![Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_motor_position.png)  reporter and ![Reset Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_reset_motor_position.png) block are useful when using this method.  

![Run Forever](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_forever.png)
Runs motor MA in forward direction at speed 50 "forever"

![Run Time](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_time.png)
Runs motors MA and MB in reverse direction at speed 30 for 1.5 seconds

![Run Rotations](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_rotations.png)
Runs motor MC in reverse direction at speed 50 for 1/2 rotation

![Run Position](https://github.com/10imaging/wiki_images/blob/master/snap_run_motor_position.png)
Runs motor MD at speed 20 to position 50.

The following command is used to stop a motor that is running "forever"

![Stop Motor](https://github.com/10imaging/wiki_images/blob/master/snap_stop_motor.png)  This case stops both motors MA and MD.

The following commands are used with the "run motor position" command.

![Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_motor_position.png)  This is a reporter block which return the current position of a motor.  

![Reset Motor Position](https://github.com/10imaging/wiki_images/blob/master/snap_reset_motor_position.png)  This block will reset the value of the current motor position to 0.  

####Sensing Blocks

To use the sensor ports on Lego based systems.  First you need to set which sensor is connected to which port (S1, S2, S3, S4) using the "Set Sensor Block"

![Set Sensor command](https://github.com/10imaging/wiki_images/blob/master/set_sensor_to.png)

To get the value of the sensor at that port use

![Get Sensor command](https://github.com/10imaging/wiki_images/blob/master/sensor_value.png)

The following is a list of supported sensors for each platform

![Sensor Table](https://github.com/10imaging/wiki_images/blob/master/SensorTable.png)

#### Control Blocks

The robot control block is used internally by the other robot commands to send commands to the robot.  You shouldn't need to use this command directly.

![Broadcast robot command](https://github.com/10imaging/wiki_images/blob/master/snap_broadcast_robot.png)
