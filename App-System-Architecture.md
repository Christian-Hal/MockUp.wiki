Our application contains multiple files but three define the main program loop.
1. `App.cpp` - initializes and stores all major components.
2. `Renderer.cpp` - handles the rendering of the active canvas.
3. `UI.cpp` - handles the rendering and implementation of the graphical user interface (GUI).

***

# `App`
`App.cpp` initializes all major components of the program and runs the main loop.
## Primary Functions:
### `init()`
Initializes the `Window`, `Renderer`, `Globals`, and `Ui` components and stores the window's initial width and height into `Globals`.
### `run()`
Runs the main program loop by calling `Renderer.beginFrame()`, `Ui.draw()`, and `Renderer.endFrame()` within a while loop.