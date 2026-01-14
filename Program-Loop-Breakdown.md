# `App`
`App.cpp` initializes all major components of the program and runs the main loop.
## Primary Functions:
### `init()`
Initializes the `Window`, `Renderer`, `Globals`, and `Ui` components and stores the window's initial width and height into `Globals`.
### `run()`
Runs the main program loop by calling `Renderer.beginFrame()`, `Ui.draw()`, and `Renderer.endFrame()` within a while loop.

***

# `Renderer`
`Renderer.cpp` handle's the OpenGL rendering, specifically the background and active Canvas.
## Primary Functions:
### `beginFrame()`
Clears the screen and sets the background color. If there is an active Canvas it renders it onto the screen via the `renderCanvas()` function.

### `endFrame()`

### `renderCanvas()`

### `createCanvasQuad()`

### `uploadTexture()`

***

# `UI`
`UI.cpp` handles the rendering and implementation of the graphical user interface (GUI).
## Primary Functions:
### `draw()`

### `getColor()`

***

# `Globals`
`Globals.cpp` stores general information needed by various parts of the program.