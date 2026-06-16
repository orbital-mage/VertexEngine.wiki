# FontRenderer

## Definition
<small>Namespace: [VertexEngine.Common.Text](Text)</small>

Renders FontStashSharp glyph quads into engine mesh and texture assets.

`public class FontRenderer : IFontStashRenderer2`

## Properties
|   |   |
| - | - |
| [TextureManager](FontRenderer#texturemanager) | Gets the [[Texture2DManager]] used for font atlas textures. |

## Methods
|   |   |
| - | - |
| [DrawQuad(...)](FontRenderer#drawquad) | Records a glyph quad for batching. |
| [CreateAssets()](FontRenderer#createassets) | Builds the [[VertexObject]] and [[Texture2D]] from recorded quads. |

### CreateAssets()
Builds and returns the [[VertexObject]] mesh and font atlas [[Texture2D]] from all recorded glyph quads.

`(VertexObject, Texture2D) CreateAssets()`

Used internally by [[TextElement]] to regenerate text geometry when the displayed string changes.
