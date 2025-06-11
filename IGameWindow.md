# IGameWindow

The `IGameWindow` interface defines the contract for a game window in the VertexEngine framework. It provides access to the root UI element, rendering options, window size, input states, and window control methods.

## Properties

- **Root** (`IElement`):  
  The root element of the window's UI hierarchy.

- **RenderOptions** (`RenderOptions`):  
  Provides rendering configuration for the window.

- **BackgroundColor** (`Vector4?`):  
  The background color of the window, represented as an optional RGBA vector.

- **Size** (`Vector2i`):  
  The size of the window in pixels.

- **KeyboardState** (`KeyboardState`):  
  The current state of the keyboard.

- **MouseState** (`MouseState`):  
  The current state of the mouse.

## Methods

- **Close()**  
  Closes the game window.

## Usage

Implement this interface to create a custom game window that integrates with the VertexEngine rendering and input systems.

```
public class MyGameWindow : IGameWindow
{
    // ...implement interface members...
}
```
