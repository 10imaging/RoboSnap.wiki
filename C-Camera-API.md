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

####rs_getFirmwareVersion()

Gets the firmware version and returns major, minor and build version.  If successful will return 0, if there was an error will return a negative number.

```C
int rs_getFirmwareVersion(int major, int minor, int build);
```

## Get data from camera

####rs_getBlocks()
Get all blocks up to max_blocks. Result is an array of block data in unsorted order.  See struct [rs_Block](https://github.com/10imaging/RoboSnap/wiki/C-Camera-API#rs_block).  Return value is the number of blocks returned.

```C
int rs_getBlocks(int max_blocks, struct rs_Block *blocks_out);
```

####rs_getShapes()
Get all shapes up to max_shapes.  Result is an array of shape data in unsorted order.  See struct [rs_Shape](https://github.com/10imaging/RoboSnap/wiki/C-Camera-API#rs_shape).  Return value is the number of shapes returned.

```C
int rs_getShapes(int max_shapes, struct rs_Shape *shapes_out);
```

####rs_getNLargeBlocks()

Get the largest N blocks for a given color signature (color_sig).  Result is an array of block data, with largest blocks first.  See struct [rs_Block](https://github.com/10imaging/RoboSnap/wiki/C-Camera-API#rs_block).  Return value is the number of blocks returned.

```C
int rs_getNLargeBlocks(int N, int color_sig, struct rs_Block *blocks_out);
```

####rs_getNLargeShapes()

Get the largest N shapes for a given [shape_type](https://github.com/10imaging/RoboSnap/wiki/C-Camera-API#shape-type-defines).  Result is an array of shape_data, with largest shapes first.  See struct [rs_Shape](https://github.com/10imaging/RoboSnap/wiki/C-Camera-API#rs_shape).  Return value is the number of shapes returned.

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
This will capture an image and store it in "/images/test.tiff".
 
```C
result = rs_capture("/images/test.tiff")
```    

####rs_capture_w_blocks

rs_capture_w_blocks() is used to take a 300x200 snapshot that includes a box around the N colored objects detected. The largest object will use a blue box and the smaller boxes will be white. "fname" is the full path of the .tiff file to store the image.  "N" is the maximum colored objects to detect.  "color_sig" is the color signature to detect or RS_ANY to get all color signatures. 

```C
int rs_capture_w_blocks(char *fname, int N, int color_sig);
```

Example:    
 This will detect the 5 largest objects of signature 1.  The image will be stored in "/images/blocks5.tiff".
  
```C
result = rs_capture_w_blocks("/images/blocks5.tiff",5,1)
```  

####rs_capture_w_shapes

rs_capture_w_shapes() is used to take a 300x200 snapshot that includes a box around the N shapes detected and the name of the shape written below the box. The largest shape will use a blue box and the smaller boxes will be white. "fname" is the full path of the .tiff file to store the image.    "N" is the maximum shapes to detect.  "shape_type" is the shape type to detect or RS_ANY to find all shapes. 

```C
int rs_capture_w_shapes(char *fname, int N, int shape_type)
```

Example:    
This will detect the 5 largest circles.  The image will be stored in "/images/test.tiff".  

```C
result = rs_capture_w_shapes("/images/test.tiff",5,RS_CIRCLE)
```

## Helper Functions

####rs_getUniqueFilename

Gets a unique tiff filename in directory "imagedir" with "prefix".  The filename will be of the form imagedir/prefix_*.tiff, where * is a unique number starting with 0.  The filename will be returned as "uniqueFname".  

```C
void rs_getUniqueFilename(char *imagedir, char *prefix, char *fname);
```

####rs_getLastFilename

Gets the last tiff filename in directory "imagedir" with "prefix".  The filename will be of the form imagedir/prefix_*.tiff, where * is the largest file.  The filename will be returned as "fname".  If there was no file of this name then -1 will be returned.  If successful 0 will be returned. 

```C
int rs_getLastFilename(char *imagedir, char *prefix, char *fname);
```

## Structures and types

####rs_Block

This is the block data structure, which defines the colored block of a given signature.  Valid signatures are 1-7.  A signature of 0 is an empty block.

```C
   struct rs_Block
   {
       int signature;  //Color signature 1-7
       int x;          //Center x coordinate of block (0-319)
       int y;          //Center y coordinate of block (0-199)
       int width;      //Width of the block
       int height;     //Height of the block
   };
```

####rs_Shape

This is the shape data structure, which defines the bounding box of a shape.  Valid shapes are defined below in [shape type defines](https://github.com/10imaging/RoboSnap/wiki/C-Camera-API#shape-type-defines).  A shape type of RS_UNKNOWN will not contain shape data.

```C
   struct rs_Shape
   {
       int  type;      //Shape type defines below
       int  x;         //Center x coordinate of the shape (0-319)
       int  y;         //Center y coordinate of the shape (0-199)
       int  width;     //Width of the bounding box of the shape
       int  height;    //Height of the bounding box of the shape
       char name[10];  //Name of the shape
    };
```
####shape type defines
```C
#define RS_UNKNOWN  -1     //Output for unknown shape
#define RS_ANY      -1     //Input to request any shape
#define RS_CIRCLE    1
#define RS_TRIANGLE  3
#define RS_RECTANGLE 4
#define RS_PENTAGON  5
#define RS_HEXAGON   6
#define RS_HEPTAGON  7
#define RS_OCTAGON   8
```