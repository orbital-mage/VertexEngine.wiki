# Texture

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Textures](Textures)</small>

Abstract base class for OpenGL textures that can be bound to a texture unit during rendering.

`public abstract class Texture : IIndexedAsset, IComparable`

Inheritance: Object → Texture

Implements: [[IIndexedAsset]]

Derived by: [[Texture2D]]

## Methods
|   |   |
| - | - |
| [Use(Dictionary&lt;Type, IAsset&gt; assets, int unit)](Texture#usedictionarytype-iasset-assets-int-unit) | Binds this texture to the specified texture unit. |
| [Use(int unit)](Texture#useint-unit) | Binds this texture to the specified texture unit. |
| [Bind()](Texture#bind) | Binds this texture to the currently active texture unit. |
| [SetMinMagFilter(TextureMinFilter min, TextureMagFilter mag)](Texture#setminmagfiltertextureminfilter-min-texturemagfilter-mag) | Sets the minification and magnification filter modes. |
| [SetWrapMode(TextureWrapMode wrapS, TextureWrapMode wrapT)](Texture#setwrapmodetexturewrapmode-wraps-texturewrapmode-wrapt) | Sets the texture wrap mode for S and T axes. |

### Use(Dictionary<Type, IAsset> assets, int unit)
Binds this texture to the specified texture unit as part of the rendering pipeline.

`void Use(Dictionary<Type, IAsset> assets, int unit)`

### Bind()
Binds this texture to the currently active OpenGL texture unit.

`void Bind()`
