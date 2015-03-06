#### Sensing Blocks

The "camera block" reporter is used to get the block coordinates of the detected object.  The return value is in the form BLOCK/BX/#/BY/#/BW/#/BH#/SIG/@  where # is a floating point value and @ is an integer.  BX,BY is the center of the detected block and BW is the width and BH is the height of the block.  The coordinates are based on the snap coordinate system (-240 to 240 in X and -180 to 180 in Y).  SIG is the signature number of the block returned.  
There is one optional argument which is the signature to match.  If provided then only blocks matching that signature will be returned.  If no value is provided then the largest block of any signature will be returned.  In the example below only the largest block of signature 1 will be returned.

![camera block](https://github.com/10imaging/wiki_images/blob/master/snap_camera_block.png)

The "get camera block" is similar except it is a command block that takes the results of the camera block and puts them into b_x, b_y, b_w, b_h and b_sig up variables.   In this example only blocks of signature 2 will be returned.

![camera get block](https://github.com/10imaging/wiki_images/blob/master/snap_camera_get_block.png)

The "camera object" reporter is used to get the largest object found.  The return value is in the form OBJECT/X/#/Y/#/W/#/H/#/COLOR/%/SHAPE$  where # is a floating point value and % is the name of the color (RED,BLUE,GREEN,...) and $ is the name of the shape (CIRCLE,TRIANGLE,RECTANGLE,PENTAGON,HEXAGON,HEPTAGON,OCTAGON,UNKNOWN).  X,Y is the center of the shape and W is the width and H is the height of the bounding rectangle around the shape.  The coordinates are based on the snap coordinate system (-240 to 240 in X and -180 to 180 in Y).  
There is two optional arguments which is the color and shape type to match.  If provided then only a object matching that type will be returned.  If no value or "ANY" is provided then the largest shape of any type will be returned. 

![camera shape reporter](https://github.com/10imaging/wiki_images/blob/master/snap_camera_shape.png)
![camera shape reporter](https://github.com/10imaging/wiki_images/blob/master/snap_camera_shape_any.png)
In these examples, the largest shape of any type will be returned.

The "get camera object" is similar except it is a command block that takes the results of the camera object reporter and puts them into x, y, w, h, color and shape variables.   

In this example the largest shape of any color will be returned.

![camera get object](https://github.com/10imaging/wiki_images/blob/master/snap_camera_get_object.png)

In this example the largest blue circle will be returned.

![camera get circle](https://github.com/10imaging/wiki_images/blob/master/snap_camera_get_object_circle.png)

Valid input colors are: ANY, RED, BLUE, GREEN, YELLOW, PURPLE, PINK, MAGENTA, ORANGE, BROWN, BLACK , WHITE, and GREY
Output Colors include UNKNOWN instead of ANY

Valid input shapes are: ANY,CIRCLE,TRIANGLE,RECTANGLE,PENTAGON,HEXAGON,HEPTAGON,OCTAGON
and output names include UNKNOWN instead of ANY

#### Looks blocks (picture taking)
'set image directory' is used to set the directory on the robot to store any captured images.  This is an optional command.  If not set, the default directory is the top level directory "/".  In the example below the directory is set to "/images".

![snap imagedir](https://github.com/10imaging/wiki_images/blob/master/snap_imagedir.png)

'set image filename' is used to set the prefix of the captured images.  This is an optional command.  If not set, the default prefix is "img". In the example below the filename is test_*.tiff.  * is a unique number starting with 0.  

![snap imagedir](https://github.com/10imaging/wiki_images/blob/master/snap_set_filename.png)

'take a picture' is used to take a 300x200 snapshot which is saved to the image directory specified (or the default of "/").  The filenames will be called img_*.tiff (or "img" will be replaced by the value set by "set image filename")  * is a unique number starting with 0.

![snap take picture](https://github.com/10imaging/wiki_images/blob/master/snap_take_picture.png)

'take a picture with N blocks' is used to take a 300x200 snapshot that includes a box around the N colored objects detected.  The largest object will use a blue box and the smaller boxes will be white.  This command has 1 optional argument N.  N is the number of boxes to display.  The default is 1.  As with "take a picture", the images are saved to the image directory specified (or the default of "/") .  The filenames will be called img_*.tiff (or "img" will be replaced by the value set my "set image filename").  * is a unique number starting with 0.

![broadcast camera snap](https://github.com/10imaging/wiki_images/blob/master/snap_picture_w_blocks.png)

'take a picture with N shapes' is used to take a 300x200 snapshot that includes a box around the N shapes detected and the name of the shape written below the box.  The largest shape will use a blue box and the smaller boxes will be white.  This command has 1 optional argument N.  N is the number of boxes to display.  The default is 1.  As with "take a picture", the images are saved to the image directory specified (or the default of "/") .  The filenames will be called img_*.tiff (or "img" will be replaced by the value set my "set image filename").  * is a unique number starting with 0.

![broadcast camera snap](https://github.com/10imaging/wiki_images/blob/master/snap_take_picture_shape.png)

#### Control blocks

The camera control block is used internally by other camera commands to control the Robovision camera.  You shouldn't need to use this command directly.

![broadcast camera](https://github.com/10imaging/wiki_images/blob/master/snap_broadcast camera.png)