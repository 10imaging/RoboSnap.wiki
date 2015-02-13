'Imagedir' is used to set the directory on the robot to store any captured images.  This is an optional command.  If not set, the default directory is the top level directory "/"

![scratch broadcast imagedir](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_imagedir.png)

'Snap' is used to take a 300x200 snapshot which is saved to imagedir.  The filenames will be called img_*.tiff.  Where * is a unique number starting with 0.

![scratch broadcast snap](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snap.png)

'Snapblock' is used to take a 300x200 snapshot that includes a box around the objects detected.  Snapblock has 2 optional arguments.  The first is the name of the prefix of the file.  In the example below the filename is "test_*.tiff".  Where * is a unique number starting with 0.  The default filename is img_*.tiff.  The file is placed in imagedir as described above.  The second optional argument is the number of blocks to display.  The default is 1.

![scratch broadcast snapblock](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_snapblock.png)

The "get block" is used to get the block coordinates of the detected object.  The values are returned in "sensor value" reporters.  There is one optional signature argument which can be used.  If provided then only blocks matching that signature will be returned.  If no signature is provided then the largest block of any signature will be returned

![scratch getblock](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getblock.png) Get the largest block of any of the signatures

![scratch getblock2](https://github.com/10imaging/wiki_images/blob/master/scratch_broadcast_getblock2.png) Get the largest block for signature 2 only

![X sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_x_sensor_value.png)
![Y sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_y_sensor_value.png)
X,Y is the center of the detected block 

![W sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_w_sensor_value.png)
![H sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_h_sensor_value.png)
W is the width and H is the height of the block.  

![SIG sensor value](https://github.com/10imaging/wiki_images/blob/master/scratch_sig_sensor_value.png)
SIG is the signature number of the block returned.  






