# TextureRenderer2D

## Definition
<small>Namespace: [VertexEngine.Common.Rendering](Rendering)</small>

A [[SimpleRenderer]] that renders the scene into an off-screen [[Texture2D]] instead of the screen.

`public class TextureRenderer2D : SimpleRenderer`

Inheritance: [[TreeRenderer]] → [[SimpleRenderer]] → TextureRenderer2D

## Constructor
|   |   |
| - | - |
| TextureRenderer2D(IElement root, Vector2i viewportSize) | Creates a renderer that outputs to a texture of the given size. |

## Properties
|   |   |
| - | - |
| [Texture](TextureRenderer2D#texture) | Gets the [[Texture2D]] render target produced after drawing. |

Useful for render-to-texture effects such as UI compositing or post-processing.
