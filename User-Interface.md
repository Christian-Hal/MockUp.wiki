# DearImGui - The graphical user interface library of choice for MockUp.

***

## Core Design:

The primary goal of MockUp's user interface was to provide a **clear** and **simple** interface without needless feature bloat or complex nested menus.

The user interface of MockUp consists of a standardized digital illustration and animation software featuring panels which surround the canvas. Where MockUp differs is the inclusion of modular UI where the user has full control of exactly which elements to show and hide, allowing users to customize the program however they see fit, aligning with MockUp's goal of simplicity and clarity.

The user interface for MockUp was contained only to two files: UI.cpp and UI.h.

***

# `UI.h`
`UI.h` contains the user defined types and method headers required for rendering the UI and handling its state.
* UIMode              -> Whether the standard panel UI is shown or the modular UI.
* UIElement           -> Defines all of the individual UI elements which are toggled in modular UI

***

# `UI.cpp` 
`UI.cpp` contains the actual implementation logic behind rendering the UI and its state.
## Primary Methods:
### `LoadTextureFromMemory`
This is a helper function to handle loading an image into an OpenGL texture from a location in memory. 

