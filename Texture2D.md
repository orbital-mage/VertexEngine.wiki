# Texture2D

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Textures](Textures)</small>

A 2D OpenGL texture loaded from an image file or allocated as an empty render target.

`public class Texture2D : Texture`

Inheritance: Object → [[Texture]] → Texture2D

## Properties
|   |   |
| - | - |
| [Size](Texture2D#size) | Gets the width and height of the texture in pixels. |

### Size
Gets the width and height of the texture in pixels.

`Vector2i Size { get; }`

## Methods
|   |   |
| - | - |
| [LoadFromFile(string file)](Texture2D#loadfromfilestring-file) | Loads a 2D texture from an image file. |
| [Empty(Vector2i size, ...)](Texture2D#emptyvector2i-size) | Creates an empty 2D texture with the given dimensions. |
| [SetBorderColor(Vector4 color)](Texture2D#setbordercolorvector4-color) | Sets the border color used when wrap mode is clamp-to-border. |
| [SetSubImageData(Vector2i offset, Vector2i size, byte[] data)](Texture2D#setsubimagedatavector2i-offset-vector2i-size-byte-data) | Uploads a sub-region of pixel data to the texture. |

### LoadFromFile(string file)
Loads a 2D texture from an image file. Supports common formats via StbImageSharp.

`static Texture2D LoadFromFile(string file)`

##### Returns:
| Type | Description |
| ---- | ----------- |
| Texture2D | A new texture containing the loaded image data. |

### Empty(Vector2i size)
Creates an empty 2D texture with the given dimensions, suitable for use as a render target.

`static Texture2D Empty(Vector2i size, PixelInternalFormat internalFormat = Rgba, PixelFormat format = Rgba, PixelType type = UnsignedByte)`

#### Example:
```csharp
var texture = Texture2D.LoadFromFile("~/my_image.png");
var renderTarget = Texture2D.Empty(new Vector2i(800, 600));
```
