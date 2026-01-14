#### Our application contains multiple files but three define the program loop.
1. `App.cpp` - initializes and stores all major components.
2. `Renderer.cpp` - handles the rendering of the loaded file.
3. `UI.cpp` - handles the rendering and implementation of the graphical user interface (GUI).

#### Files are handled and stored via the developed *Canvas system*
1. `Canvas.cpp` - Defines the Canvas class that stores the image's pixel and layer data.
2. `CanvasManager.cpp` - Handles the creation and storing of Canvas objects and allows the system to interact with Canvases.