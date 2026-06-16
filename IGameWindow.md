# IGameWindow

## Definition
<small>Namespace: [[VertexEngine]]</small>

Represents the interface for a game window, exposing the scene root, render options, and input state.

`public interface IGameWindow`

Implemented by: [[GameWindow]]

## Properties
|   |   |
| - | - |
| [Root](IGameWindow#root) | Gets or sets the root element of the scene. |
| [RenderOptions](IGameWindow#renderoptions) | Gets the default [[RenderOptions]] for the window. |
| [BackgroundColor](IGameWindow#backgroundcolor) | Gets or sets the color that clears the screen before every frame. |
| [Size](IGameWindow#size) | Gets or sets the client size of the window. |
| [KeyboardState](IGameWindow#keyboardstate) | Gets the current keyboard state. |
| [MouseState](IGameWindow#mousestate) | Gets the current mouse state. |

### Root
Gets or sets the root element of the scene.

`IElement Root { get; set; }`

### RenderOptions
Gets the default [[RenderOptions]] for the window. Used as a fallback when an element does not define its own render options.

`RenderOptions RenderOptions { get; }`

### BackgroundColor
Gets or sets the color that clears the screen before every frame.

`Vector4? BackgroundColor { get; set; }`

### Size
Gets or sets the client size of the window.

`Vector2i Size { get; set; }`

### KeyboardState
Gets the current state of the keyboard as of the last time the window processed events.

`KeyboardState KeyboardState { get; }`

### MouseState
Gets the current state of the mouse as of the last time the window processed events.

`MouseState MouseState { get; }`

## Methods
|   |   |
| - | - |
| [Close()](IGameWindow#close) | Closes the window. |

### Close()
Closes the window.

`void Close()`
