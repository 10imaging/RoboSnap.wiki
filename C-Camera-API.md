## Setup commands

#### rs_init() 

Initializes the RoboSnap camera.  If return_value=0 then initialization was successful, else there was an error.  This call is **required**.  

```C
int rs_init();
```

####rs_close()

Closes the RoboSnap camera.  This is **required**, otherwise the camera may not start successfully on subsequent runs.

```C
void rs_close();
```

####rs_get_firmware_version()

Gets the firmware version and returns major, minor and build version.  If successful will return 0, if there was an error will return a negative number.

```C
int rs_get_firmware_version(int major, int minor, int build);
```

## Get data from camera

####rs_get_blocks()
Get all blocks up to max_blocks. Result is an array of block data in unsorted order.  See struct rs_Block.  Return value is the number of blocks returned.

```C
int rs_get_blocks(int max_blocks, struct rs_Block *blocks_out);
```

####rs_get_shapes()
Get all shapes up to max_shapes.  Result is an array of shape data in unsorted order.  See struct rs_Shape.  Return value is the number of shapes returned.

```C
int rs_get_shapes(int max_shapes, struct rs_Shape *shapes_out);
```

####rs_getNLargeBlocks()

Get the largest N blocks for a given color signature (color_sig).  Result is an array of block data, with largest blocks first.  See struct [rs_Block](https://github.com/10imaging/RoboSnap/wiki/C-Camera-API#rs_Block).  Return value is the number of blocks returned.

```C
int rs_getNLargeBlocks(int N, int color_sig, struct rs_Block *blocks_out);
```

####rs_getNLargeShapes()

Get the largest N shapes for a given shape_type.  Result is an array of shape_data, with largest shapes first.  See struct rs_Shape.  Return value is the number of shapes returned.

```C
int rs_getNLargeShapes(int N, int shape_type, struct rs_Shape *shapes_out);
```

## Capture image commands

####rs_capture

rs_capture() is used to take a 300x200 snapshot and save it as a .tiff to the full path "fname". If capture is successful 0 will be returned, otherwise a negative number will be returned.

```C
int rs_capture(char *fname);
```

Example:    
`result = rs_capture("/images/test.tiff")`  This will capture an image and store it in "/images/test.tiff".    

####rs_capture_w_blocks

rs_capture_w_blocks() is used to take a 300x200 snapshot that includes a box around the N colored objects detected. The largest object will use a blue box and the smaller boxes will be white. "fname" is the full path of the .tiff file to store the image.  "N" is the maximum colored objects to detect.  "color_sig" is the color signature to detect or RS_ANY to get all color signatures. 

```C
int rs_capture_w_blocks(char *fname, int N, int color_sig);
```

Example:    
`result = rs_capture_w_blocks("/images/blocks5.tiff",5,1)`  This will detect the 5 largest objects of signature 1.  The image will be stored in "/images/blocks5.tiff".  

####rs_capture_w_shapes

rs_capture_w_shapes() is used to take a 300x200 snapshot that includes a box around the N shapes detected and the name of the shape written below the box. The largest shape will use a blue box and the smaller boxes will be white. "fname" is the full path of the .tiff file to store the image.    "N" is the maximum shapes to detect.  "shape_type" is the shape type to detect or RS_ANY to find all shapes. 

```C
int rs_capture_w_shapes(char *fname, int N, int shape_type)
```

Example:    
`result = rs_capture_w_shapes("/images/test.tiff",5,RS_CIRCLE)`  This will detect the 5 largest circles.  The image will be stored in "/images/test.tiff".  


is the tiff filename to store the file, "prefix" is the prefix of the file.  The file will be captured as imagedir/prefix_*.tiff, where * is a unique number starting with 0.  The filename will be returned as "uniqueFname".  
## Structures and types

####rs_Block

 
```C
   struct rs_Block
   {
       int signature;
       int x;
       int y;
       int width;
       int height;
   };
```

####rs_Shape

```C
   struct rs_Shape
   {
       uint16_t type;
       uint16_t x;
       uint16_t y;
       uint16_t width;
       uint16_t height;
       char     name[10];
    };
```
shape_types:
* ANY      -1
* CIRCLE    1
* TRIANGLE  3
* RECTANGLE 4
* PENTAGON  5
* HEXAGON   6
* HEPTAGON  7
* OCTAGON   8