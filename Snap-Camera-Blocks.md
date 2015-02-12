#### Sensing Blocks

The "camera block" reporter is used to get the block coordinates of the detected object.  The return value is in the form PIXY/X/#/Y/#/W/#/H#/SIG@  where # is a floating point value and @ is an integer.  X,Y is the center of the detected block and W is the width and H is the height of the block.  The coordinates are based on the snap coordinate system (-240 to 240 in X and -180 to 180 in Y).  SIG is the signature number of the block returned.  
There is one optional argument which is the signature to match.  If provided then only blocks matching that signature will be returned.  If no value is provided then the largest block of any signature will be returned.  In the example below only the largest block of signature 1 will be returned.

![camera block](https://github.com/10imaging/RoboSnap/blob/master/Images/snap_camera_block.png)

The "get camera block" is similar except it is a command block that takes the results of the camera block and puts them into block_x, block_y, block_w, block_h and block_sig variables. (Note that you must create these variables in your snap project if you want to use this block).  In this example only blocks of signature 2 will be returned.

![camera get block](https://github.com/10imaging/RoboSnap/blob/master/Images/snap_camera_get_block.png)

#### Looks blocks (picture taking)
'set image directory' is used to set the directory on the robot to store any captured images.  This is an optional command.  If not set, the default directory is the top level directory "/".  In the example below the directory is set to "/images".

![snap imagedir](https://github.com/10imaging/RoboSnap/blob/master/Images/snap_imagedir.png)

'set image filename' is used to set the prefix of the captured images.  This is an optional command.  If not set, the default prefix is "img". In the example below the filename is test_*.tiff.  * is a unique number starting with 0.  

![snap imagedir](https://github.com/10imaging/RoboSnap/blob/master/Images/snap_set_filename.png)

'take a picture' is used to take a 300x200 snapshot which is saved to the image directory specified (or the default of "/").  The filenames will be called img_*.tiff (or "img" will be replaced by the value set my "set image filename")  * is a unique number starting with 0.

![snap take picture](https://github.com/10imaging/RoboSnap/blob/master/Images/snap_take_picture.png)

'take a picture with N blocks' is used to take a 300x200 snapshot that includes a box around the N objects detected.  The largest object will use a blue box and the smaller boxes will be white.  This command has 1 optional argument N.  N is the number of boxes to display.  The default is 1.  As with "take a picture", the images are saved to the image directory specified (or the default of "/") .  The filenames will be called img_*.tiff (or "img" will be replaced by the value set my "set image filename").  * is a unique number starting with 0.

![broadcast camera snap](https://github.com/10imaging/RoboSnap/blob/master/Images/snap_picture_w_blocks.png)

#### Control blocks

The camera control block is used internally by other camera commands to control the Robovision camera.  You shouldn't need to use this command directly.

![broadcast camera](https://github.com/10imaging/RoboSnap/blob/master/Images/snap_broadcast camera.png)