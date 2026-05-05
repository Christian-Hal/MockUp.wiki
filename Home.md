# MockUp - A Lightweight and Open Source Drawing and Animation software
Welcome to the Wiki, here you can find some basic information about the app. For more detailed information, you can click on a tab to view information on the given component.

***

## What is MockUp?:

MockUp is an open-source drawing and animation software. Lightweight with an emphasis on layout animation.

## What features does MockUp currently have?:

MockUp's feature list can be broken down into four main categories:
| **Illustration** | **Animation** | **User Specific** | **Canvas Specific** |
|:---:|:---:|:---:|---|
| Drawing with various colors, brushes, and brush sizes. | Creation, deletion, and management of animation **frames**. | Settings menu where user can change various app defaults. | Creation of multiple canvas to draw on. |
| Creation, deletion, and management of canvas **layers**. | Use of an animation layout template. | Customizable keybinds that allow quick actions by the user. | Selection of various preset sizes and custom sizes. |
| User can import their own custom brushes for use in the app. Currently supported brush types are .png/jpg, .kpp, and .gbr. | Animation playback (& adjustable playback speed). | Choice of default UI and a customizable, modular UI setup. | Changeable paper color. |
| Undo/Redo functionality for drawing | Toggle-able onion skins (& adjustable onion skin count). |  | Choice of creating an Illustration or Animation canvas.  |
| Illustrations can be saved and loaded using various file types. Currently supported types are .jpg, .png, and .ora. | Animations can be saved and loaded as a directory of images. |  |  |

## What C++ libraries does MockUp use?:

**`GLM (OpenGL Mathematics)`** - A header-only C++ math library used for matrix calculations and transformations, designed to match with OpenGL conventions.

**`GLFW (Graphics Library Framework)`** - Lightweight library used for creating our window, managing the OpenGL context, and handling input.

**`stb_image (stbi)`** - An image loading library used to load and save image files (PNG, JPG, etc.).

**`GLAD`** - An OpenGL function loader that retrieves the correct function pointers for the OpenGL version being used.

**`Dear ImGui`** A light weight GUI library normally used to quickly create developer tools and in-app interfaces.