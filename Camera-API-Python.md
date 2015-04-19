## Setup commands

#### rs_init() 

Initializes the RoboSnap camera.  If result=0 then initialization was successful, else there was an error.  If there is an error, a PyExc_RuntimeError will also occur.  This call is **required**.  

`result = rs_init()`

####rs_close()

Closes the RoboSnap camera.  This is **required**, otherwise the camera may not start successfully on subsequent runs.

`rs_close()`

####rs_getFW()

Gets the firmware version and returns it as a string of the form major.minor.build version.  If there is an error, will set a PyExc_RuntimeError.

`version = rs_getFW()`

Example output:    
2.0.4

## Get data from camera

####rs_getObjects
Get all objects of a given 
[color_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#color_type) and [shape_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#shape_type).  color_type and shape_type are optional - default is all colors and shapes.  Result is a string of shape_data of the format: [type:%2u ctype:%2u w:%3u h:%3u x:%3u color:%s name:%s].  Where type is the 
[shape_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#shape_type) and ctype is the [color_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#color_type), w and h are the width and height of the bounding rectangle of the shape, and x and y are the center of the shape and color is the color_name and name is the shape_name.  The output list is unsorted.

`shape = rs_getShapes(color_type,shape_type)`

Example:    
  `shape = rs_getShapes(2,3)`  get all yellow triangles

Result:     
`   [type: 3 ctype: 2 w:200 h:200 x:200 y:200 color:YELLOW shape:TRIANGLE]`    
`   [type: 3 ctype: 2 w:100 h:100 x: 50 y: 50 color:YELLOW shape:TRIANGLE]`

####rs_getNLargeObjects

Get the largest N objects for a given 
[color_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#color_type) and [shape_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#shape_type).  N is required, color_type and shape_type are optional - default is all color_types and shape_types.  Result is a string of shape_data of the format: [type:%2u ctype:%2u w:%3u h:%3u x:%3u color:%s shape:%s].  Where type is the 
[shape_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#shape_type) and ctype is the [color_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#color_type), w and h are the width and height of the bounding rectangle of the shape, and x and y are the center of the shape and color is the name of the color and shape is the name of the shape.  List is in sorted order, with largest shapes first.

`shape = rs_getNLargeObjects(N,color_type,shape_type)`

Example:    
  `shape = rs_getNLargeObjects(1,5,1)`  get the largest Blue Circle

Result:  
`    [type: 1 ctype: 5 w:200 h:200 x:200 y:200 color:BLUE shape:CIRCLE]`

Example:    
  `shape = rs_getNLargeObjects(2)`    get the 2 largest shapes of any color and shape

Result:  
`[type: 4 ctype: 1 w:100 h:100 x:  0 y:  0 color:RED shape:RECTANGLE]`  
`[type: 1 ctype: 4 w:200 h:200 x:200 y:200 color:GREEN shape:CIRCLE]`

## Capture image commands

####rs_capture

rs_capture() is used to take a 300x200 snapshot. This first optional parameter is "imagedir" which is the directory to store the file, the default is "/".  The next parameter, "prefix" is optional and will default to "img" and the filename will be "img_*.png", where * is a unique number starting with 0.  

`result = rs_capture(imagedir, prefix)`

Example:    
`result = rs_capture()`  This will capture an image and store it in "/img_*.png".  The result will be the string "Image saved to /img_0.png" or will be an error message if there was an error.

Example:    
`result = rs_capture("/images","test")`   The image will be stored in "/images/test_*.png".  The result will be the string "Image saved to /images/test_0.png" or will be an error message if there was an error.

####rs_capture_w_objects

rs_capture_w_objects() is used to take a 300x200 snapshot that includes a box around the N objects detected and the name of the color and shape written below the box. The largest object will use a blue box and the smaller boxes will be white. This first optional parameter is "imagedir" which is the directory to store the file.  The next parameter, "prefix" is optional and will default to "img" and the filename will be "img_*.png", where * is a unique number starting with 0.  "N" is the maximum shapes to detect, and defaults to 1.  [color_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#color_type) is the color and [shape_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-Python#shape_type) is the shape to detect,  the default is any color or shape. 

`result = rs_capture_w_objects(imagedir, prefix, N, color_type, shape_type)`

Example:    
`result = rs_capture_w_objects()`  This will detect the largest object of any color and shape.  The image will be stored in "/img_*.png".  The result will be the string "Image saved to /img_0.png" or will be an error message if there was an error.

Example:    
`result = rs_capture_w_shapes("/images","test",5,6,1)`  This will detect the 5 largest purple circles.  The image will be stored in "/images/test_*.png".  The result will be the string "Image saved to /images/test_0.png" or will be an error message if there was an error.

## Helper Commands

####rs_getLastFilename

Gets the last png filename in directory "imagedir" with "prefix".  The filename will be of the form imagedir/prefix_*.png, where * is the largest number.  The filename will be returned as "fname".  If there was no file of this name then -1 will be returned. 

`  fname = rs_getLastFilename(imagedir, prefix)`

### Constants

#### color_type
* ANY -1
* RED 1
* ORANGE 2
* YELLOW 3
* GREEN 4
* BLUE 5
* PURPLE 6
* PINK 7

#### shape_type
* ANY      -1
* CIRCLE    1
* TRIANGLE  3
* RECTANGLE 4
* PENTAGON  5
* HEXAGON   6
* HEPTAGON  7
* OCTAGON   8
