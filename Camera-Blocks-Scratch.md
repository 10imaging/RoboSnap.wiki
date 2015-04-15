'IMAGEDIR' is used to set the directory on the robot to store any captured images.  This is an optional command.  If not set, the default directory is the top level directory "/".  In the example below the directory is set to "/images".

![scratch broadcast imagedir](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_imagedir.png)

'FILE_PREFIX' s used to set the prefix of the captured images. This is an optional command. If not set, the default prefix is "img". In the example below the filename is test_*.tiff. * is a unique number starting with 0.

![scratch broadcast file_prefix](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_file_prefix.png)

'SNAP' is used to take a 300x200 snapshot which is which is saved to the image directory specified (or the default of "/"). The filenames will be called img_*.tiff (or "img" will be replaced by the value set by "FILE_PREFIX") * is a unique number starting with 0.

![scratch broadcast snap](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snap.png)

'SNAPBLOCK' is used to take a 300x200 snapshot that includes a box around the N colored objects detected.  The largest object will use a blue box and the smaller boxes will be white. This command has 1 optional argument N. N is the number of boxes to display. The default is 1.  As with "take a picture", the images are saved to the image directory specified (or the default of "/") . The filenames will be called img_*.tiff (or "img" will be replaced by the value set my "set image filename"). * is a unique number starting with 0.

![scratch broadcast snapblock](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snapblock.png)

'SNAPSHAPE' is used to take a 300x200 snapshot that includes a box around the N shapes detected and the name of the shape written below the box.  The largest shape will use a blue box and the smaller boxes will be white. This command has 1 optional argument N. N is the number of boxes to display. The default is 1.  As with "take a picture", the images are saved to the image directory specified (or the default of "/") . The filenames will be called img_*.tiff (or "img" will be replaced by the value set my "set image filename"). * is a unique number starting with 0.

![scratch broadcast snapblock](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snapshape.png)

'GETBLOCK' is used to get the block coordinates of the detected colored object.  The values are returned in "sensor value" reporters.  There is one optional signature argument which can be used.  If provided then only blocks matching that signature will be returned.  If no signature is provided then the largest block of any signature will be returned

![scratch getblock](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getblock.png) Get the largest block of any of the signatures

![scratch getblock2](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getblock2.png) Get the largest block for signature 2 only

![X sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_x_sensor_value.png)
![Y sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_y_sensor_value.png)
BX,BY is the center of the detected block 

![W sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_w_sensor_value.png)
![H sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_h_sensor_value.png)
BW is the width and BH is the height of the block.  

![SIG sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_sig_sensor_value.png)
SIG is the signature number of the block returned.  

"GETSHAPE" is used to get the largest shape detected.  The values are returned in "sensor value" reporters.  There is one optional shape type argument which can be used.  Shape types are:  CIRCLE, TRIANGLE, SQUARE, PENTAGON, HEXAGON, HEPTAGON, OCTAGON. If provided then only blocks matching that shape will be returned.  If no shape type is provided then the largest shape of any type will be returned

![scratch getshape](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getshape.png) Get the largest shape of any type

![scratch getshape circle](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getshape_circle.png) Get the largest circle only

![SX sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_sx_sensor_value.png)
![SY sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_sy_sensor_value.png)
SX,SY is the center of the detected shape 

![SW sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_sw_sensor_value.png)
![SH sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_sh_sensor_value.png)
SW is the width and SH is the height of the block.  

![NAME sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_name_sensor_value.png)
NAME is the name of the shape returned - can be CIRCLE, TRIANGLE, SQUARE, PENTAGON, HEXAGON, HEPTAGON, OCTAGON or UNKNOWN.  




