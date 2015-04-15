####Motors
The "RUN" motor block allows you to move one or more motors (MA, MB, MC, MD) given a speed and a method.  The speed ranges between -100 and 100, where negative numbers move the motor in the reverse direction.  There are 4 methods for running the motor.  The "FOREVER" mode turns the motor on until it is stopped with the "stop motor" or other "run motor" command.  "TIME" allows you to run the motor for a designated amount of time which is specified in seconds.  The third method "ROTATIONS" allows you to rotate the motor for a specified number of rotations.  For example, 1 will rotate the motor 1 complete rotation and 0.5 will rotate the motor halfway around.  "POSITION" will allow you to move the motor to a specific position.  Position is based on pulses (similar to degrees since there are 360 pulses in 1 rotation).  This is useful if you want to move to a known location.  The "motor position" reporter and "reset motor position" block are useful when using this method (see below).  Note that the RUN and STOP commands are the only commands which take multiple motor values.  This allows you to synchronize your motors.

![broadcast ma](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_ma_speed.png)
Runs motor MA in forward direction at speed 100 "forever"

![broadcast Time](https://github.com/10imaging/wiki_images/blob/master/scratch_motor_time.png)
Runs motors MA and MB in reverse direction at speed 30 for 1.5 seconds

![broadcast Rotations](https://github.com/10imaging/wiki_images/blob/master/scratch_motor_rotations.png)
Runs motor MC in reverse direction at speed 50 for 1/2 rotation

![broadcast Position](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_position.png)
Runs motor MD at speed 20 to position 50.

The following command is used to stop a motor that is running "forever"

![Stop Motor](https://github.com/10imaging/wiki_images/blob/master/scratch_stop_ma.png)  This case stops both motors MA and MD.

The following commands are used with the "run motor position" command.

To find out the current position of a motor use "GET POSITION" and then the value will be available as a "sensor value"

![Get position](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_get_position.png)

![Get position](https://github.com/10imaging/wiki_images/blob/master/scratch_position_sensor_value.png)

And to reset the position back to 0 use 

![Reset position](https://github.com/10imaging/wiki_images/blob/master/scratch_reset_position.png)

####Sensors

To use the sensor ports on Lego based systems, you first need to set which sensor is connected to which port (S1, S2, S3, S4).  

Valid sensor types for the BrickPi are: TOUCH, ULTRASONIC

![broadcast s1](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_s1.png)

Once the sensor is setup, you call UPDATE to get the latest sensor values, which will be available through "sensor value".

![broadcast update](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_update.png)

![sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_sensor_value.png)

Note:  In Scratch it is necessary to wait 1 second between calling update and reading the value

![wait](https://github.com/10imaging/wiki_images/blob/master/scratch_wait.png)

The following is a list of supported sensors for each platform and the value outputted.

![Sensor Table](https://github.com/10imaging/wiki_images/blob/master/SensorTable.png)

