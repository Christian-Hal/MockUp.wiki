***
# `Input Manager`
`InputManager.cpp` is what defines the InputManger class. This manages and updates the keyboard and mouse inputs so that it can interact with the rest of the system.
## Primary Functions:
### `init(GLFWwindow* window)`
This function initializes the InputManager by setting the callback functions for mouse, cursor, keyboard, and scrollwheel.
### `update()`
This function updates the `deltaX`, `deltaY`, `lastX`, and `lastY`. The `deltaX` and `deltaY` are the difference between the last x and y coordinates of the mouse and the current x and y coordinates. The `lastX` and `lastY` are updated to the current x and y coordinates.
### `IsMousePressed(int button)`
Takes in one parameter `button`: a specified mouse button. This function returns `True` if the specified mouse button is currently pressed, `False` if it is not pressed. 
### `getMouseX()`
Returns the current X coordinate of the mouse.
### `getMouseY()`
Returns the current Y coordinate of the mouse.
### `getMouseDeltaX()`
Returns the difference between the current x coordinate and the last x coordinate
### `getMouseDeltaY()`
Returns the difference between the current y coordinate and the last y coordinate