# Texture2DManager

## Definition
<small>Namespace: [VertexEngine.Common.Text](Text)</small>

FontStashSharp texture backend that creates and updates engine [[Texture2D]] instances for font atlases.

`public class Texture2DManager : ITexture2DManager`

## Methods
|   |   |
| - | - |
| [CreateTexture(int width, int height)](Texture2DManager#createtextureint-width-int-height) | Creates an empty [[Texture2D]] for a font atlas page. |
| [GetTextureSize(object texture)](Texture2DManager#gettexturesizeobject-texture) | Returns the size of a texture object. |
| [SetTextureData(object texture, Rectangle bounds, byte[] data)](Texture2DManager#settexturedataobject-texture-rectangle-bounds-byte-data) | Uploads pixel data to a sub-region of the texture. |

Used internally by [[FontRenderer]] to manage font atlas textures.
