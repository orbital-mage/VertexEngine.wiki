# Transform2D

## Definition
<small>Namespace: [VertexEngine.Graphics2D.Assets](Graphics2D)</small>

A viewport-aware 2D transform that maps normalized or screen coordinates to a model matrix.

`public class Transform2D : Transform`

Inheritance: Object → [[Transform]] → Transform2D

## Properties
|   |   |
| - | - |
| [Translation](Transform2D#translation) | Gets or sets the translation as a `Vector2`. |
| [Scale](Transform2D#scale) | Gets or sets the scale as a `Vector2`. |
| [Rotation](Transform2D#rotation) | Gets or sets the rotation in degrees. |
| [Position](Transform2D#position) | Gets or sets the screen-space position as a `Vector2i`. |
| [Size](Transform2D#size) | Gets or sets the size in screen pixels as a `Vector2i`. |

Setting `Position` or `Size` automatically converts screen coordinates to a model matrix with aspect-ratio correction.

Raises [[Transform#transformchanged|TransformChanged]] when the matrix changes.

Used by [[Element2D]], [[TextElement]], and [[TextureElement]].
