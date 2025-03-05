# GameWindow

## Definition
<small>Namespace: [[VertexEngine]]<small>

Represents the window containing the program, and organizes all game logic.

`public abstract class GameWindow : OpenTK.Windowing.Desktop.GameWindow, IGameWindow`

Inheritence: Object → [NativeWindow](https://opentk.net/api/OpenTK.Windowing.Desktop.NativeWindow.html) → [OpenTK.Windowing.Desktop.GameWindow](https://opentk.net/api/OpenTK.Windowing.Desktop.GameWindow.html) → GamwWindow

Implements: [[IGameWindow]]

## Constructor
|   |   |
| - | - |
| GameWindow(GameWindowSettings gameWindowSettings, NativeWindowSettings nativeWindowSettings) | Initializes a new instance of [[GameWindow]] with specific [GameWindowSettings](https://opentk.net/api/OpenTK.Windowing.Desktop.GameWindowSettings.html) and [NativeWindowSettings](https://opentk.net/api/OpenTK.Windowing.Desktop.NativeWindowSettings.html) |

## Fields
|   |   |
| - | - |
| [CurrentWindow](GameWindow#currentwindow) |The instance of the last [GameWindow](GameWindow) to call its' OnUpdateFrame method. |
| [CurrentWindowSize](GameWindow#currentwindowsize) | The [ClientSize](GameWindow#clientsize) of the [CurrentWindow](GameWindow#currentwindow). |
| [CurrentRenderOptions](GameWindow#currentrenderoptions) | The [RenderOptions](GameWindow#renderoptions) of the [CurrentWindow](GameWindow#currentwindow). |
| [CurrentKeyboardState](GameWindow#currentkeyboardstate) | The [KeyboardState](GameWindow#keyboardstate) of the [CurrentWindow](GameWindow#currentwindow). |
| [CurrentMouseState](GameWindow#currentmousestate) | The [MouseState](GameWindow#mousestate) of the [CurrentWindow](GameWindow#currentwindow). |

### CurrentWindow
The instance of the last [GameWindow](GameWindow) to call its' OnUpdateFrame method.

`public static IGameWindow CurrentWindow { get; }`

### CurrentWindowSize
The [ClientSize](GameWindow#clientsize) of the [CurrentWindow](GameWindow#currentwindow).

`public static Vector2i CurrentWindowSize { get; }`

### CurrentRenderOptions
The [RenderOptions](GameWindow#renderoptions) of the [CurrentWindow](GameWindow#currentwindow).

`public static Vector2i CurrentRenderOptions { get; }`

### CurrentKeyboardState
The [KeyboardState](GameWindow#keyboardstate) of the [CurrentWindow](GameWindow#currentwindow).

`public static Vector2i CurrentKeyboardState { get; }`

### CurrentMouseState
The [MouseState](GameWindow#mousestate) of the [CurrentWindow](GameWindow#currentwindow).

`public static Vector2i CurrentMouseState { get; }`

## Properties
|   |   |
| - | - |
| [Root](GameWindow#root) | Gets or sets the root element of the scene. |
|[RenderOptions](GameWindow#renderoptions)|Gets the [RenderOptions](RenderOptions) of the current [Root](GameWindow#root)|
|[BackgroundColor](GameWindow#backgroundcolor)|Gets or sets the color that clears the screen before every frame.|
| [ClientSize](GameWindow#clientsize) | Gets or sets a [Vector2i](https://opentk.net/api/OpenTK.Mathematics.Vector2i.html) structure that contains the client size of this window. |
| [KeyboardState](GameWindow#keyboardstate) | Gets the current state of the keyboard as of the last time the window processed events. |
| [MouseState](GameWindow#mousestate) | Gets the current state of the mouse as of the last time the window processed events. |

### Root
Gets or sets the root element of the scene.

`public IElement Root { get; set; }`

### RenderOptions
Gets the [[RenderOptions]] of the current [Root](GameWindow#Root)

`public RenderOptions RenderOptions { get; }`

### BackgroundColor
Gets or sets the color that clears the screen before every frame.

`public Vector4? BackgroundColor { set; get; }`

### ClientSize
Gets or sets a [Vector2i](https://opentk.net/api/OpenTK.Mathematics.Vector2i.html) structure that contains the client size of this window.

`public Vector2i ClientSize { get; set; }`

### KeyboardState
Gets the current state of the keyboard as of the last time the window processed events.

`public KeyboardState KeyboardState { get; }`

### MouseState
Gets the current state of the mouse as of the last time the window processed events.

`public MouseState MouseState { get; }`

## Methods
|   |   |
| - | - |
| [Run()](GameWindow/Methods#run) | Initialize the update thread (if using a multi-threaded context, and enter the game loop of the GameWindow). |
| [OnLoad()](GameWindow/Methods#onload) | Run immediately after Run() is called. |
| [OnDraw(FrameEventArgs args)](GameWindow/Methods#ondrawframeeventargs-args) | Run when the window is ready to draw the [TreeRenderer](TreeRenderer). |
| [OnUpdateFrame(FrameEventArgs args)](GameWindow/Methods#onupdateframeframeeventargs-args) | Run when the window is ready to update. |
| [OnResize(ResizeEventArgs e)](GameWindow/Methods#onresizeresizeeventargs-e) | Run when the window is resized. |
| [Close()](GameWindow/Methods#close) | Closes this window. |