#### Sensing Blocks

The "get object" block is used to get the largest object found.  If color and/or shape are provided then the largest object of that type is returned. The values:  x, y, w, h, color and shape are returned.  x,y is the center of the object and w is the width and h is the height of the bounding box around the object.  The coordinates are based on the snap coordinate system (-240 to 240 in X and -180 to 180 in Y).  color and shape are the names of color and shape found - or unknown if unable to detect.

In this example the largest shape of any color will be returned.

![camera get object](https://github.com/10imaging/wiki_images/blob/master/snap_camera_get_object.png)

In this example the largest blue circle will be returned.

![camera get circle](https://github.com/10imaging/wiki_images/blob/master/snap_camera_get_object_circle.png)

Valid input colors are: ANY, RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE, PINK
Output Colors include UNKNOWN instead of ANY

Valid input shapes are: ANY,CIRCLE,TRIANGLE,RECTANGLE,PENTAGON,HEXAGON,HEPTAGON,OCTAGON
and output names include UNKNOWN instead of ANY

#### Looks blocks (picture taking)
'set image directory' is used to set the directory on the robot to store any captured images.  This is an optional command.  If not set, the default directory is the top level directory "/".  In the example below the directory is set to "/images".

![snap imagedir](https://github.com/10imaging/wiki_images/blob/master/snap_imagedir.png)

'set image filename' is used to set the prefix of the captured images.  This is an optional command.  If not set, the default prefix is "img". In the example below the filename is test_*.png.  * is a unique number starting with 0.  

![snap filename](https://github.com/10imaging/wiki_images/blob/master/snap_set_filename.png)

'take a picture' is used to take a 300x200 snapshot which is saved to the image directory specified (or the default of "/").  The filenames will be called img_*.png (or "img" will be replaced by the value set by "set image filename")  * is a unique number starting with 0.

![snap take picture](https://github.com/10imaging/wiki_images/blob/master/snap_take_picture.png)

'take a picture with N objects' is used to take a 300x200 snapshot that includes a box around the N shapes detected of the specified color and shape and writes the name of the color and shape written below the box.  The largest shape will use a blue box and the smaller boxes will be white.  This command has 3 arguments N, color and shape.  N is the number of boxes to display.  The default is 1.  If the color is specified (RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE, PINK) then only objects of that color will be selected.  If shape is specified (CIRCLE,TRIANGLE,RECTANGLE,PENTAGON,HEXAGON,HEPTAGON,OCTAGON) then only objects of that shape will be selectes.  As with "take a picture", the images are saved to the image directory specified (or the default of "/") .  The filenames will be called img_*.png (or "img" will be replaced by the value set my "set image filename").  * is a unique number starting with 0.

In this example a picture will be taken with 1 box around the largest object of any shape or color

![picture any object](https://github.com/10imaging/wiki_images/blob/master/snap_picture_any_object.png)

In this example a picture will be taken with boxes around the 3 largest red triangles

![picture red triangle](https://github.com/10imaging/wiki_images/blob/master/snap_picture_red_triangle.png)

Once you have taken a picture you can show it on the Snap! stage with "show last picture".  This will draw the last picture you have taken using the directory set with ![snap imagedir](https://github.com/10imaging/wiki_images/blob/master/snap_imagedir.png) and prefix set with ![snap filename](https://github.com/10imaging/wiki_images/blob/master/snap_set_filename.png).

![show last picture](https://github.com/10imaging/wiki_images/blob/master/snap_show_last_picture.png)

#### Control blocks

The camera control block is used internally by other camera commands to control the Robovision camera.  You shouldn't need to use this command directly.

![broadcast camera](https://github.com/10imaging/wiki_images/blob/master/snap_broadcast camera.png)