# `Canvas`
`Canvas.cpp` is what defines the Canvas class. This stores a file's pixel and layer data in a way that can interacted with by the rest of the system.
## Primary Functions:
### `Canvas(int w, int h)`
The Canvas constructor that takes in two integer parameters `w` : Width and `h` : Height; these are used to create a Canvas object of size Width x Height. The constructor also initializes the default background layer and drawing layer, and sets their initial pixel colors.
### `setPixel(int x, int y, Color color)`
This function takes in three parameters: two integer values `x` and `y` and a Color value `color`. It then locates the pixel `(x,y)` on the current layer and sets its color to the given `color`.
> Color is a struct defined in `Canvas.cpp`, it contains four unsigned chars `r`, `g`, `b`, and `a`.
***
# `Canvas Manager`
`CanvasManager.cpp` is what handles the creation, storage, and interaction of Canvas objects with the rest of the system.
## Primary Functions:
