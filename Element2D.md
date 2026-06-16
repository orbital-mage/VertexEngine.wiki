# Element2D

## Definition
<small>Namespace: [VertexEngine.Graphics2D.Elements](Graphics2D)</small>

A general-purpose 2D scene element with material, 2D transform, and camera support.

`public class Element2D : Element, IMaterialElement, ITransformElement2D, ICameraElement<Camera2D>`

Inheritance: Object → [[Element]] → Element2D

## Constructor
|   |   |
| - | - |
| Element2D() | Initializes an empty 2D element. |
| Element2D(VertexObject? vertexObject) | Initializes with the given mesh and default color shader. |
| Element2D(VertexObject? vertexObject, Shader? shader) | Initializes with the given mesh and shader. |

## Properties
|   |   |
| - | - |
| [Material](Element2D#material) | Gets or sets the element's [[Material]]. |
| [Textures](Element2D#textures) | Gets the texture [[AssetSet]]. |
| [LocalTransform](Element2D#localtransform) | Gets or sets the local [[Transform2D]]. |
| [GlobalTransform](Element2D#globaltransform) | Gets or sets the global [[Transform2D]]. |
| [UseScreenTransform](Element2D#usescreentransform) | Gets or sets whether to use screen-space coordinates. |
| [Camera](Element2D#camera) | Gets or sets the [[Camera2D]]. Defaults to a new [[Camera2D]]. |

Face culling is disabled by default for 2D rendering.

#### Example:
```csharp
var square = new Element2D(Shapes.Square)
{
    Material = { { MaterialUniforms.Color, Vector3.UnitX } },
    GlobalTransform = { Size = new Vector2i(180, 40) }
};
```
