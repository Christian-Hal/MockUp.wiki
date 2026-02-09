***
# `Frame Renderer`

`FrameRenderer.cpp` defines the way our program defines frame data and it also bleeds into saving. 

`FrameRenderer.cpp` accesses and updates the `Canvas` object using data saved in 3 different types of files:
* meta.dat: This saves a small amount of data that might change that the canvas cant keep track of, such as the number of frames, the current frame, the current canvas, and number of canvases
* layerData.dat: This saves all of the canvas information (layers info and number of layers) on a specific frame. There is one file of this type for each frame.
* frameData.dat: This saves all of the frame data and is put into a vector when a certain canvas is loaded

## Primary Functions
NOTE: All functions aside from `FrameRenderer()` are static. Only reference them as static. 
### `FrameRenderer()`
This is the init function and defines the variables `curFrame`, `numFrames`, `curCanvas`, and `numCanvas`. This function is called one time when the program is started.
values: 
* numFrames = 0
* numCanvas = 0
* curCanvas = -1
* curFrame = -1

### `newCanvas(Canvas* oldCanvas, Canvas* newCanvas)`
This function is called in the `CanvasManager` class when a new canvas is being created
This function starts by saving the frame and canvas data of the old canvas
This adds one to `numCanvas` and sets the current canvas to the newly created canvas. It then saves all of the current data 
### `updateCanvas(Canvas* oldCanvas, Canvas* newCanvas)`

### `createFrame(Canvas& canvas)`

### `removeFrame(Canvas& canvas)`

### `selectFrame(Canvas& canvas, int frameDelta)`

### `play(Canvas& canvas)`

### `shutdown()`


***