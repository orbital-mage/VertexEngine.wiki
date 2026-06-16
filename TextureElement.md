# TextureElement

## Definition
<small>Namespace: [VertexEngine.Graphics2D.Elements](Graphics2D)</small>

A screen-space textured quad element sized to its [[Texture2D]] with alpha blending enabled.

`public class TextureElement : Element, IMaterialElement, ITransformElement2D, ICameraElement<Camera2D>`

Inheritance: Object → [[Element]] → TextureElement

## Constructor
|   |   |
| - | - |
| TextureElement(Texture2D texture) | Creates a textured quad using the default texture shader. |
| TextureElement(Texture2D texture, Shader shader) | Creates a textured quad with a custom shader. |

## Properties
|   |   |
| - | - |
| [Texture](TextureElement#texture) | Gets the source [[Texture2D]]. |
| [Material](TextureElement#material) | Gets the [[Material]] with the texture binding. |
| [Textures](TextureElement#textures) | Gets the texture [[AssetSet]]. |
| [LocalTransform](TextureElement#localtransform) | Gets or sets the local [[Transform2D]]. |
| [GlobalTransform](TextureElement#globaltransform) | Gets or sets the global [[Transform2D]]. |
| [Camera](TextureElement#camera) | Gets or sets the [[Camera2D]]. |

The element's [[GlobalTransform]] size is automatically set to the texture dimensions.
