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
### `importBrush(const std::string& path)`
This function takes in a single parameter, an std::string `path` that points to the brush file. The function first adds the file path into the loaded_Brush_Paths vector, then copies the file over to the projects `assets/brushes` folder, and passes the path into the `loadbrush()` function.
### `loadBrush(const std::string& path)`
This function takes in a single parameter, an std::string `path` that points to the brush file. The function then grabs the file and loads it in based on the file type (MockUp currently supports .gbr, .png, .jpg, and .kpp brush types). The loaded brush is then added the the loaded_Brushes vector.
> For .png and .jpg it simply loads the image in as the brush tip and uses the default BrushTool settings. For .gbr and .kpp it reads in the files binary to extract the specific brush settings and uses the default BrushTool settings for anything it cannot grab from the file.
### `deleteBrush(int index)`
This function takes in a single parameter, an int value `index`. The function then erases the brush located at the given index in the loaded_Brushes vector and deletes the corresponding file from the `assets/brushes` folder using the path found at the given index in the loaded_Brush_Paths vector.
### `generateBrushDab(int brushSize)`
This function takes in a single parameter, an int value `brushSize`. The function generates the image that is stamped onto the active canvas when drawing by taking the active brush's tip and scaling it to the given brushSize.

### `getActiveBrush()`
Returns a reference to the active BrushTool object.