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

####rs_getShapes

####rs_dumpBlocks()
prints all of the blocks founds.  Format
dump_info = rs_dumpBlocks()

####rs_getNLargeBlocks

Get the largest N blocks for a given color signature.  N is required, color_sig is optional - default is all signatures.

`block = rs_getNLargeBlocks(N,color_sig)`

Examples: 

get the largest block of signature 1

  `block = rs_getNLargeBlocks(1,1)`

get the 5 largest blocks of any color

  `block = rs_getNLargeBlocks(5)`

####rs_getNLargeShapes

Get the largest N shapes for a given shape_type.  N is required, shape_type is optional - default is all shape_types.

`shape = rs_getNLargeShapes(N,shape_type)`

Examples: 

get the largest Circle

  `shape = rs_getNLargeShapes(1,1)`

Results:  
    [type:1 w:200 h: 200 x:200 y:200 name:CIRCLE]

get the 2 largest shapes of any type

  `shape = rs_getNLargeShapes(2)`

Results:  
`[type:4 w:100 h: 100 x:0 y:0 name:RECTANGLE]`  
`[type:1 w:200 h: 200 x:200 y:200 name:CIRCLE]`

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