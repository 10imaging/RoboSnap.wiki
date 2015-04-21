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

####rs_getObjects()
Get all objects up to max_objects of a specified color or RS_ANY for any color.  Result is an array of object data in unsorted order.  See struct [rs_Object](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#rs_object).  Return value is the number of objects returned.

```C
int rs_getShapes(int max_objects, int colors, struct rs_Object *objects_out);
```

####rs_getNLargeObjects()

Get the largest N objects for a given [color_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#color-type-defines) and [shape_type](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#shape-type-defines).  RS_ANY can be used for color_type or shape_type if any color or shape can be used.  Result is an array of shape_data, with largest shapes first.  See struct [rs_Object](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#rs_object).  Return value is the number of shapes returned.

```C
int rs_getNLargeShapes(int N, int color_type, int shape_type, struct rs_Object *objects_out);
```

## Capture image commands

####rs_capture

rs_capture() is used to take a 300x200 snapshot and save it as a .png to the full path "fname". If capture is successful 0 will be returned, otherwise a negative number will be returned.

```C
int rs_capture(char *fname);
```

Example:    
This will capture an image and store it in "/images/test.png".
 
```C
result = rs_capture("/images/test.png")
```    

####rs_capture_w_objects

rs_capture_w_objects() is used to take a 300x200 snapshot that includes a box around the N objects detected and the name of the color and shape written below the box. The largest object will use a blue box and the smaller boxes will be white. "fname" is the full path of the .png file to store the image.    "N" is the maximum shapes to detect.  ["color_type"](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#color-type-defines) is the color to detect or RS_ANY for all colors and ["shape_type"](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#shape-type-defines) is the shape type to detect or RS_ANY to find all shapes. 

```C
int rs_capture_w_objects(char *fname, int N, int color_type, int shape_type)
```

Example:    
This will detect the 5 largest circles of any color.  The image will be stored in "/images/test.png".  

```C
result = rs_capture_w_objects("/images/test.png",5,RS_ANY,RS_CIRCLE)
```

## Helper Functions

####rs_getUniqueFilename

Gets a unique filename of a given extension "ext" in directory "imagedir" with "prefix".  The filename will be of the form imagedir/prefix_*.ext, where * is a unique number starting with 0.  The filename will be returned as "uniqueFname".  

```C
void rs_getUniqueFilename(char *imagedir, char *prefix, char *ext, char *uniqueFname);
```
Example:    
This will get the next sequential file "/images/test*.png".  

```C
rs_getUniqueFilename("/images","test","png",uniqueFname)
```

####rs_getLastFilename

Gets the last filename in directory "imagedir" with "prefix" and extension "ext".  The filename will be of the form imagedir/prefix_*.ext, where * is the largest file.  The filename will be returned as "fname".  If there was no file of this name then -1 will be returned.  If successful 0 will be returned. 

```C
int rs_getLastFilename(char *imagedir, char *prefix, char *ext, char *fname);
```

## Structures and types

####rs_Object

This is the object data structure, which defines the bounding box of an object.  Objects have a color and shape associated with them.  Valid shapes are defined below in [shape type defines](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#shape-type-defines) as well as [color type defines](https://github.com/10imaging/RoboSnap/wiki/Camera-API-C#color-type-defines).

```C
   struct rs_Object
   {
       int  x;              //Center x coordinate of the shape (0-319)
       int  y;              //Center y coordinate of the shape (0-199)
       int  width;          //Width of the bounding box of the shape
       int  height;         //Height of the bounding box of the shape
       int  color_type;     //Color type defines below
       char color_name[10]; //Color name
       int  shape_type;     //Shape type defines below
       char shape_name[10]; //Name of the shape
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
####color type defines
```C
#define RS_RED       1
#define RS_ORANGE    2
#define RS_YELLOW    3
#define RS_GREEN     4
#define RS_BLUE      5
#define RS_PURPLE    6
#define RS_PINK      7
#define RS_NUM_COLORS  7
```