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

`shape = rs_getNLargeShapes(shape_type)`

Example:    
  `shape = rs_getNLargeShapes(3)`  get all triangles

Result:     
`   0 [type: 3 w:200 h:200 x:200 y:200 name:TRIANGLE]`    
`   1 [type: 3 w:100 h:100 x: 50 y: 50 name:TRIANGLE]`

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

####rs_getNLargeShapes

Get the largest N shapes for a given shape_type.  N is required, shape_type is optional - default is all shape_types.  Result is a string of shape_data of the format: [type:%2u w:%3u h:%3u x:%3u name:%s].  Where type is the type of the shape (see below), w and h are the width and height of the bounding rectangle of the shape, and x and y are the center of the shape and name is the name of the shape.  List is in sorted order, with largest shapes first.

`shape = rs_getNLargeShapes(N,shape_type)`

Example:    
  `shape = rs_getNLargeShapes(1,1)`  get the largest Circle

Result:  
`    [type: 1 w:200 h:200 x:200 y:200 name:CIRCLE]`

Example:    
  `shape = rs_getNLargeShapes(2)`    get the 2 largest shapes of any type

Result:  
`[type: 4 w:100 h:100 x:  0 y:  0 name:RECTANGLE]`  
`[type: 1 w:200 h:200 x:200 y:200 name:CIRCLE]`

shape_types:
* ANY      -1
* CIRCLE    1
* TRIANGLE  3
* RECTANGLE 4
* PENTAGON  5
* HEXAGON   6
* HEPTAGON  7
* OCTAGON   8

####rs_capture

####rs_capture_w_blocks

####rs_capture_w_shapes