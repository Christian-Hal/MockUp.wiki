***
# `DrawEngine`
`DrawEngine.cpp` is what defines the DrawEngine component. This class handles brush stamping by converting raw mouse input into smoothed strokes rendered on the canvas.
## Primary Functions:
### `start()`
Starts up the `DrawEngine`. Alerts both the `StrokeManager` and active canvas that a new draw stroke has begun.
### `processMousePos(double canvasX, double canvasY)`
This function takes in two parameters: two double values `canvasX` and `canvasY`; these are then passed into the `StrokeManager` to be processed and added to the current draw stroke.
### `drawPath(const std::vector<glm::vec2>& eventPath)`
This function takes in a single parameter: a vector of vec2s `eventPath`, which is a collection of points that need to be draw. The function then iterates through each point and stamps the current brushdab at the current spacing value.
### `stampBrush(glm::vec2 position)`
This function takes in a single parameter: a vec2 `position`. The function then stamps the current brush dab onto the active canvas, using the given position value as its center point.
### `update()`
This function is called every frame while the `DrawEngine` is drawing and forces it to process all currently stored canvas positions and draw each one.
### `stop()`
Stops up the `DrawEngine`. Alerts both the `StrokeManager` and active canvas that the current draw stroke has ended.
### `setBrushDab(std::vector<float> newBrushDab, float spacing, int drawSize)`
Called by the `AppController` whenever an update is made to any of the brush settings. It updates the basic brush settings needed when drawing. 
### `setColor(Color newColor)`
Called by the `AppController` whenever the active draw color is changed. It tells the `DrawEngine` what color to draw with.
### `setCanvas(Canvas& newCanvas)`
Called by the `AppController` whenever the active Canvas is changed. It tells the `DrawEngine` what Canvas to draw onto.

***
# `StrokeManager`
`StrokeManager.cpp` is what defines the StrokeManager class, which is used by the DrawEngine. This class handles the accumulation and smoothing of raw input points and turns them into a refined stroke path using incremental filtering.
## Primary Functions:

### `beginStroke()`
Resets the stroke and event path vectors.

### `addPoint(glm::vec2 point)`
This function takes in a single parameter: a vec2 `point`, which is then aded to the current stroke path vector.

### `process()`
This function is called every frame by the `DrawEngine` while drawing; it iterates through the current stroke path, smooths each one before popping it from the current stroke path into the event path. The function then returns the just smoothed event path.

### `smoothPoint(glm::vec2 point)`
This function takes in a single parameter: a vec2 `point`, which is then smoothed using an exponential moving average filter. When a new stroke is started, the first point passed in is not smoothed and smoothing starts on the next point passed in.

### `endStroke()`
Quickly processes any remaining stroke points and then resets the stroke and event path vectors.
