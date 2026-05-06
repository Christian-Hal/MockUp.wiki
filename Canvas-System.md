***
# `Canvas`
`Canvas.cpp` is what defines the Canvas class. This stores a file's pixel and layer data in a way that can interacted with by the rest of the system.
## Primary Functions:
### `Canvas(int w, int h)`
The Canvas constructor that takes in two integer parameters `w` : Width and `h` : Height; these are used to create a Canvas object of size Width x Height. The constructor also initializes the default background layer and drawing layer, and sets their initial pixel colors.
### `setPixel(int x, int y, Color color)`
This function takes in three parameters: two int values `x` and `y` and a Color value `color`. It then locates the pixel `(x,y)` on the current layer and sets its color to the given `color`.
> Color is a struct defined in `Canvas.cpp`, it contains four unsigned chars `r`, `g`, `b`, and `a`.
### `getPixel(int x, int y)`
This function takes in two int parameters `x` and `y`. It then uses these values to locate the pixel `(x,y)` on the current layer and return its current color value.
### `createLayer()`
Creates a new layer for the Canvas and sets it to the active layer to be drawn on.
### `removeLayer()`
Removes the active layer from the Canvas.
### `selectLayer(int layerNum)`
This function takes in an int parameter 'layerNum', which represents the layer index, and sets the active layer to the given index.
***
# `Canvas Manager`
`CanvasManager.cpp` is what handles the creation, storage, and interaction of Canvas objects with the rest of the system.
## Primary Functions:
### `createCanvas(int width, int height)`
This function takes in two int parameters `width` and `height`. It then creates a new Canvas object using the given 'width' and 'height' values, adds it to a list of loaded Canvas objects, and sets it as the active Canvas.
### `getActive()`
Returns a reference to the active Canvas object.
### `hasActive()`
Returns the boolean `True` if the `CanvasManager` has a canvas loaded and returns `False` otherwise. 
***
# `Canvas Manipulation`
`CanvasManipulation.cpp` is what handles the rotating, panning, zoom of Canvas objects.
## Primary Functions:
### `panning(Canvas& canvas, double deltaX, double deltaY)`
This functions takes in 3 parameters, a Canvas, the change of the mousse's x coordinates, and the change of the mousse's y coordinates. It then updates the offset of the given Canvas based on x and y deltas.
### `rotating(Canvas& canvas, double xpos, double ypos)`
This functions takes in 3 parameters, a Canvas, the mousse's x coordinates, and the mousse's y coordinates. It then updates the rotation of the Canvas based on the x and y coordinates given.
### `zooming(Canvas& canvas, double yoffset, float zoomSpeed, double xpos, double ypos, GLFWwindow* window)`
This function takes in 6 parameters, a Canvas, the yoffset, the zoomspeed, the x coordinate of the mouse, the y coordinate of the mouse, and the current window the program is running in. It then uses the zoomSpeed and the yoffset to calculate the new zoom of the Canvas. It finishes by adjusting the view to be based on the mouse x and y coordinates instead of the center of the screen.
### `centerCamera(Canvas& canvas)`
This function takes in a single parameter of a Canvas to reset the zoom, rotation, and offset of the Canvas to default.