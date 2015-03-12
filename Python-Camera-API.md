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

####rs_getBlocks()
Get all blocks for a given color signature. color_sig is optional - default is all signatures. Result is a string of block_data of the format: %2u [sig:%2u w:%3u h:%3u x:%3u a:%3u]. Where sig is the color signature of the block, w and h are the width and height of the bounding rectangle of the block, and x and y are the center of the block and a is the area of the bounding rectangle.  List is unsorted.

`block_data = rs_getBlocks(color_sig)`

Example:    
`block_data = rs_getBlocks(2)` get blocks of signature 2

Result:    
`0 [sig: 2 w:200 h:200 x:200 y:200 a:40000]`    
`1 [sig: 2 w:100 h: 50 x: 20 y: 50 a:5000]`


####rs_getShapes
Get all shapes for a given shape_type.  shape_type is optional - default is all shape_types.  Result is a string of shape_data of the format: %2u [type:%2u w:%3u h:%3u x:%3u name:%s].  Where the first value is an index.  type is the type of the shape (see below), w and h are the width and height of the bounding rectangle of the shape, and x and y are the center of the shape and name is the name of the shape.  List is unsorted.

`shape = rs_getShapes(shape_type)`

Example:    
  `shape = rs_getShapes(3)`  get all triangles

Result:     
`   0 [type: 3 w:200 h:200 x:200 y:200 name:TRIANGLE]`    
`   1 [type: 3 w:100 h:100 x: 50 y: 50 name:TRIANGLE]`

shape_types:
* ANY      -1
* CIRCLE    1
* TRIANGLE  3
* RECTANGLE 4
* PENTAGON  5
* HEXAGON   6
* HEPTAGON  7
* OCTAGON   8

####rs_getNLargeBlocks

Get the largest N blocks for a given color signature.  N is required, color_sig is optional - default is all signatures.  Result is a string of block_data of the format: [sig:%2u w:%3u h:%3u x:%3u a:%3u].  Where sig is the color signature of the block, w and h are the width and height of the bounding rectangle of the block, and x and y are the center of the block and a is the area of the bounding rectangle.  List is in sorted order, with largest blocks first.

`block_data = rs_getNLargeBlocks(N,color_sig)`

Example:     
  `block_data = rs_getNLargeBlocks(1,1)`  get the largest block of signature 1

Result:    
    `[sig: 1 w:200 h:200 x:200 y:200 a:40000]`

Example:    
  `block_data = rs_getNLargeBlocks(3)`  get the 5 largest blocks of any color

Result:    
    `[sig: 2 w:100 h:200 x:100 y: 50 a:20000]`    
    `[sig: 1 w:200 h:200 x:200 y:200 a:40000]`    
    `[sig: 1 w: 80 h:100 x: 50 y:100 a:8000]`    

####rs_getNLargeObjects

Get the largest N objects for a given color_type and shape_type.  N is required, color_type and shape_type are optional - default is all color_types and shape_types.  Result is a string of shape_data of the format: [type:%2u w:%3u h:%3u x:%3u name:%s].  Where type is the type of the shape (see below), w and h are the width and height of the bounding rectangle of the shape, and x and y are the center of the shape and name is the name of the shape.  List is in sorted order, with largest shapes first.

`shape = rs_getNLargeObjects(N,color_type,shape_type)`

Example:    
  `shape = rs_getNLargeObjects(1,5,1)`  get the largest Blue Circle

Result:  
`    [type: 1 w:200 h:200 x:200 y:200 name:CIRCLE]`

Example:    
  `shape = rs_getNLargeObjects(2)`    get the 2 largest shapes of any type and color

Result:  
`[type: 4 w:100 h:100 x:  0 y:  0 name:RECTANGLE]`  
`[type: 1 w:200 h:200 x:200 y:200 name:CIRCLE]`

color_types:
* RED 1
* ORANGE 2
* YELLOW 3
* GREEN 4
* BLUE 5
* PURPLE 6
* MAGENTA 7
* PINK 8

shape_types:
* ANY      -1
* CIRCLE    1
* TRIANGLE  3
* RECTANGLE 4
* PENTAGON  5
* HEXAGON   6
* HEPTAGON  7
* OCTAGON   8

## Capture image commands

####rs_capture

rs_capture() is used to take a 300x200 snapshot. This first optional parameter is "imagedir" which is the directory to store the file, the default is "/".  The next parameter, "prefix" is optional and will default to "img" and the filename will be "img_*.tiff", where * is a unique number starting with 0.  

`result = rs_capture(imagedir, prefix)`

Example:    
`result = rs_capture()`  This will capture an image and store it in "/img_*.tiff".  The result will be the string "Image saved to /img_0.tiff" or will be an error message if there was an error.

Example:    
`result = rs_capture("/images","test")`   The image will be stored in "/images/test_*.tiff".  The result will be the string "Image saved to /images/test_0.tiff" or will be an error message if there was an error.

####rs_capture_w_blocks

rs_capture_w_blocks() is used to take a 300x200 snapshot that includes a box around the N colored objects detected. The largest object will use a blue box and the smaller boxes will be white. This first optional parameter is "imagedir" which is the directory to store the file.  The next parameter, "prefix" is optional and will default to "img" and the filename will be "img_*.tiff", where * is a unique number starting with 0.  "N" is the maximum colored objects to detect, and defaults to 1.  "sig" is the color signature to detect,  the default is all signatures. 

`result = rs_capture_w_blocks(imagedir, prefix, N, sig)`

Example:    
`result = rs_capture_w_blocks()`  This will detect the largest block of any color/signature.  The image will be stored in "/img_*.tiff".  The result will be the string "Image saved to /img_0.tiff" or will be an error message if there was an error.

Example:    
`result = rs_capture_w_blocks("/images","test",5,1)`  This will detect the 5 largest objects of signature 1.  The image will be stored in "/images/test_*.tiff".  The result will be the string "Image saved to /images/test_0.tiff" or will be an error message if there was an error.

####rs_capture_w_shapes

rs_capture_w_shapes() is used to take a 300x200 snapshot that includes a box around the N shapes detected and the name of the shape written below the box. The largest shape will use a blue box and the smaller boxes will be white. This first optional parameter is "imagedir" which is the directory to store the file.  The next parameter, "prefix" is optional and will default to "img" and the filename will be "img_*.tiff", where * is a unique number starting with 0.  "N" is the maximum shapes to detect, and defaults to 1.  "shape_type" is the shape type to detect,  the default is all types. 

`result = rs_capture_w_shapes(imagedir, prefix, N, shape_type)`

Example:    
`result = rs_capture_w_shapes()`  This will detect the largest shape of any type.  The image will be stored in "/img_*.tiff".  The result will be the string "Image saved to /img_0.tiff" or will be an error message if there was an error.

Example:    
`result = rs_capture_w_shapes("/images","test",5,1)`  This will detect the 5 largest circles.  The image will be stored in "/images/test_*.tiff".  The result will be the string "Image saved to /images/test_0.tiff" or will be an error message if there was an error.

shape_types:
* ANY      -1
* CIRCLE    1
* TRIANGLE  3
* RECTANGLE 4
* PENTAGON  5
* HEXAGON   6
* HEPTAGON  7
* OCTAGON   8