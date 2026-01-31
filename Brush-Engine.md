***
# `BrushTool`
`BrushTool.cpp` is what defines the Brush class. This stores all of the BrushTool's information, including:
* tipWidth              ->   Width of the brush tip image
* tipHeight             ->   Height of the brush tip image
* tipAlpha              ->   tipWidth x tipHeight bitmap alpha values
* spacing               ->   Distance between stamps
* hardness              ->   Binary value that tells if the brush is : Hard (1) or Soft (0)
* opacity               ->   Overall brush opacity
* rotateWithStroke      ->   Boolean variable that determines if the brush rotates
* brushName             ->   Name of the brush

`BrushTool class was modeled off of basic Krita and GIMP brush file types.`

## Primary Functions:
### `BrushTool(int w, int h, std::string name)`
The BrushTool constructor that takes in two integer parameters `w` and `h` and the string parameter `name`; these are used to create a BrushTool object with tipWidth : `w`, tipHeight : `h`, and brushName : `name`. It also initializes it with default values for its other values:
* tipAlpha              ->   tipWidth x tipHeight bitmap filled with 1.0f alpha values
* spacing               ->   0.25f
* hardness              ->   1.0f 
* opacity               ->   1.0f
* rotateWithStroke      ->   false

### `BrushTool()`
The BrushTool constructor that takes in no parameters and initializes a 'blank' BrushTool object with default entries for all of its values:
* tipWidth              ->   0
* tipHeight             ->   0
* tipAlpha              ->   Empty vector
* spacing               ->   0.0f
* hardness              ->   0.0f
* opacity               ->   0.0f
* rotateWithStroke      ->   false
* brushName             ->   "Untitled"

***
# `BrushManager`
`BrushManager.cpp` is what handles the loading, storage, and interaction of BrushTool objects with the rest of the system.
## Primary Functions:
### `init()`
This function initializes the BrushManager by loading in all of the pre-saved default brushes and storing them in the system. It then sets the active brush and alerts the system of the change. 
### `loadBrushTipFromPNG(const std::string& path, BrushTool& outBrush)`
This function takes in two parameters, a std::string `path` and a BrushTool object reference `outBrush`. It then uses the `stbi` library to load the image at the given path and use it to set the `tipWidth`, `tipHeight`, and `tipAlpha` values of the given BrushTool.
### `loadBrushFromGBR(const std::string& path, BrushTool& outBrush)`
This function takes in two parameters, a std::string `path` and a BrushTool object reference `outBrush`. It then uses the `fstream` file reader class to read in the binary values stored in the `.gbr` file at the given path and stores that information into the given BrushTool. 

`The layout of a .gbr file can be found at this site > (https://developer.gimp.org/core/standards/gbr/#header)`
### `getActiveBrush()`
Returns a reference to the active BrushTool object.