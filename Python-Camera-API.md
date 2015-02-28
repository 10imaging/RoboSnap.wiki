## Setup commands

#### rs_init() 
Initializes the RoboSnap camera.  if result=0 then initialization was successful, else there was an error.  This call is required.

####rs_close()
Closes the RoboSnap camera.  This is required, otherwise the camera may not start successfully on subsequent runs.

####rs_getFW()
Get the firmware version.

version = rs_getFW()

Example output:
RoboSnap Firmware Version: 2.0.4

## Get data from camera

####rs_getBlocks()


####rs_getShapes

####rs_dumpBlocks()
prints all of the blocks founds.  Format
dump_info = rs_dumpBlocks()

####rs_getNLargeBlocks

####rs_getNLargeShapes
Get the largest N shapes for a given shape_type.  N is required, shape_type is optional - default is all shape_types.

shape = rs_getNLargeShapes(N,shape_type)

Example - gets the largest Circle
  shape = rs_getNLargeShapes(1,1)
Example - gets the 5 largest of any shape
  shape = rs_getNLargeShapes(5)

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