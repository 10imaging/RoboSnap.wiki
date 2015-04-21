'IMAGEDIR' is used to set the directory on the robot to store any captured images.  This is an optional command.  If not set, the default directory is the top level directory "/".  In the example below the directory is set to "/images".

![scratch broadcast imagedir](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_imagedir.png)

'FILE_PREFIX' s used to set the prefix of the captured images. This is an optional command. If not set, the default prefix is "img". In the example below the filename is test_*.png. * is a unique number starting with 0.

![scratch broadcast file_prefix](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_file_prefix.png)

'SNAP' is used to take a 300x200 snapshot which is which is saved to the image directory specified (or the default of "/"). The filenames will be called img_*.png (or "img" will be replaced by the value set by "FILE_PREFIX") * is a unique number starting with 0.

![scratch broadcast snap](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snap.png)

'SNAPOBJECT' is used to take a 300x200 snapshot that includes a box around the N objects detected of specified color and shape with the name of the color and shape written below the box.  The largest object will use a blue box and the smaller boxes will be white. This command has 3 optional arguments. The first is N, which is the number of boxes to display. The default is 1.  The 2nd parameter is the color.  Valid colors are: ANY, RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE, and PINK.  The 3rd parameter is shape.  Valid shapes are: ANY, CIRCLE, TRIANGLE, SQUARE, PENTAGON, HEXAGON, HEPTAGON, OCTAGON. If provided then only blocks matching the color and shape will be returned.  If no color type or ANY is provided then the largest object of any color will be detected.  If no shape type or ANY is provided then the largest shape of any type will be detected. As with "SNAP", the images are saved to the image directory specified (or the default of "/") . The filenames will be called img_*.png (or "img" will be replaced by the value set my "set image filename"). * is a unique number starting with 0.

![scratch broadcast snapobject](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snapobject.png) Takes an images and draws a box around the largest object of any color and shape.

![scratch broadcast snapobject rectangle](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snapobject_3_rectangles.png) Takes an images and draws a box around the 3 largest rectangles of any color.

"GETOBJECT" is used to get the largest object detected.  The values are returned in "sensor value" reporters.  There is an optional color_type and shape type argument.  Valid color types are: ANY, RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE, and PINK.  Valid Shape types are:  CIRCLE, TRIANGLE, SQUARE, PENTAGON, HEXAGON, HEPTAGON, OCTAGON. If provided then only blocks matching the color and shape will be returned.  If no color type or ANY is provided then the largest object of any color will be returned.  If no shape type or ANY is provided then the largest shape of any type will be returned

![scratch getobject](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getobject.png) Get the largest object of any color and shape

![scratch getshape circle](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getobject_red_circle.png) Get the largest circle only

![X sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_x_sensor_value.png)
![Y sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_y_sensor_value.png)
X,Y is the center of the detected object 

![W sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_w_sensor_value.png)
![H sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_h_sensor_value.png)
W is the width and H is the height of the object.  

![COLOR sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_color_sensor_value.png)
COLOR is the name of the color returned - can be RED, ORANGE, YELLOW, GREEN, BLUE, PURPLE, and PINK or UNKNOWN.  

![SHAPE sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_shape_sensor_value.png)
SHAPE is the name of the shape returned - can be CIRCLE, TRIANGLE, SQUARE, PENTAGON, HEXAGON, HEPTAGON, OCTAGON or UNKNOWN.  



