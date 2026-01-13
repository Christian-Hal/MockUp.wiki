# Welcome to the Capstone Project wiki!
***
## Implemented Feature Breakdown
- Drawing and Erasing at a set brush size.
- A color wheel allows for choice of draw color.
- Can create new files.
- Can save drawn images to your local system (as a png).
- A layer system exists but is not yet fully functional
***
## Project Framework Overview and File Breakdown
#### Our application contains multiple files but three define the program loop.
1. `App.cpp` - initializes and stores all major components.
2. `Renderer.cpp` - handles the rendering of the loaded file.
3. `UI.cpp` - handles the rendering and implementation of the graphical user interface (GUI).

#### Files are handled and stored via the developed *Canvas system*
1. `Canvas.cpp` - Defines the Canvas class that stores the files pixel and layer data.
2. `CanvasManager.cpp` - Handles the creation and storing of Canvas objects and allows the system to interact with a Canvas.