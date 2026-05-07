***
# `Input Manager`
`InputManager.cpp` is what defines the InputManger class. This manages and updates the keyboard and mouse inputs so that it can interact with the rest of the system.
## Primary Functions:
### `buildMouseState()`
This function creates and returns a `MouseState` object containing the current mouse coordinates, movement delta values, and mouse button states.
### `bindMouseCallbacks(MouseMoveCallback moveCb, MouseButtonCallback buttonCb, MouseScrollCallback scrollCb)`
This function stores the callback functions for mouse movement, mouse button input, and mouse wheel scrolling so they can be triggered during GLFW input events.
### `bindInputActionCallback(InputActionCallback actionCb)`
This function stores the callback function used to dispatch `InputAction` events to the application controller.
### `init(GLFWwindow* window)`
This function initializes the InputManager by setting the callback functions for mouse, cursor, keyboard, and scrollwheel.
### `update()`
This function updates the `deltaX`, `deltaY`, `lastX`, and `lastY`. The `deltaX` and `deltaY` are the difference between the last X and Y coordinates of the mouse and the current X and Y coordinates. The `lastX` and `lastY` are updated to the current X and Y coordinates.
### `IsMousePressed(int button)`
Takes in one parameter `button`: a specified mouse button. This function returns `True` if the specified mouse button is currently pressed, `False` if it is not pressed. 
### `getMouseX()`
Returns the current X coordinate of the mouse.
### `getMouseY()`
Returns the current Y coordinate of the mouse.
### `getMouseDeltaX()`
Returns the difference between the current X coordinate and the last X coordinate.
### `getMouseDeltaY()`
Returns the difference between the current Y coordinate and the last Y coordinate.
### `mouseButtonCallBack(GLFWwindow* window, int button, int action, int mods)`
This functions takes in 4 parameters, `window`: the window where the program is currently running, `button`: a mouse button, `action`: pressed or not pressed, and `mods`: additional modifying keys. This function updates the current mouse button states and forwards the event to the application callback system.
### `cursorPosCallBack(GLFWwindow* window, double xpos, double ypos`
This function takes in 3 parameters, `window`: the active program window, `xpos`: the current x coordinate of the mouse, and `ypos`: the current y coordinate of the mouse. It updates mouse position values, calculates movement deltas, and forwards mouse movement events to the application.
### `scrollCallBack(GLFWwindow* window, double xoffset, double yoffset)`
This function takes in 3 parameters, `window`: the active program window, `xoffset`: horizontal scroll movement, and `yoffset`: vertical scroll movement. It handles scroll wheel input and forwards the scroll event to the application callback system.
### `keyboardCallBack(GLFWwindow* window, int key, int scancode, int action, int mods)`
This function takes in 5 parameters, `window`: the active program window, `key`: the keyboard key involved, `scancode`: the platform-specific scan code, `action`: whether the key was pressed or released, and `mods`: currently active modifier keys. This function processes keyboard input, handles key rebinding logic, and activates matching input actions.
### `bindAction(InputAction action, int key, int mods)`
This function takes in 3 parameters, `action`: the action being assigned, `key`: the keyboard key to bind, and `mods`: modifier keys used with the key. This function assigns a key combination to an `InputAction` while preventing duplicate keybind conflicts.
### `StartRebind(InputAction action)`
This function takes in 1 parameter, `action`: the `InputAction` that will receive a new keybind. This function enables key rebinding mode.
### `IsWaitingForRebind()`
Returns `True` if the program is currently waiting for a new keybind input and `False` otherwise.
### `getRebindFail()`
Returns `True` if the previous key rebinding attempt failed and `False` otherwise.
### `isModifierKey(int key)`
This function takes in 1 parameter, `key`: a keyboard key. This function checks whether the key is considered a modifier or restricted key that should not be used alone as a hotkey.
### `getHotkeyString(InputAction action)`
This function takes in 1 parameter, `action`: an `InputAction`. This function returns the readable string representation of the keybind assigned to the action. If no keybind exists, `"Unbound"` is returned.
### `getKeybind(const KeyCombo& combo)`
This function takes in 1 parameter, `combo`: a `KeyCombo` object. This function converts the key combination into a readable string format such as `"Ctrl+Z"`.
### `shutdown()`
This function performs shutdown cleanup tasks. Currently, it saves all current keybindings before the application closes.
### `saveKeybinds()`
This function saves all currently assigned keybindings into the `keybinds.json` configuration file.
### `loadKeybinds()`
This function loads keybindings from the `keybinds.json` configuration file and restores them into the application.
### `bindDefaultKeybinds()`
This function creates and assigns the default keybindings used by the application.
### `unbindAction(InputAction action)`
This function takes in 1 parameter, `action`: an `InputAction`. This function removes the keybinding associated with that action.