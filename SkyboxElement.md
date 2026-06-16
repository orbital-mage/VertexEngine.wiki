# SkyboxElement

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Elements](Graphics3D)</small>

An inward-facing cubemap skybox drawn as a cube with depth test set to `Lequal`.

`public class SkyboxElement : Element, ICameraElement<PerspectiveCamera>, IMaterialElement`

Inheritance: Object → [[Element]] → SkyboxElement

## Constructor
|   |   |
| - | - |
| SkyboxElement(Cubemap cubemap) | Creates a skybox using the given [[Cubemap]] texture. |

## Properties
|   |   |
| - | - |
| [Camera](SkyboxElement#camera) | Gets or sets the [[PerspectiveCamera]] used to render the skybox. |
| [Material](SkyboxElement#material) | Gets the [[Material]] with the cubemap binding. |
| [Textures](SkyboxElement#textures) | Gets the texture [[AssetSet]]. |

The skybox uses [[Shapes.Cube]] geometry and a dedicated cubemap shader. Assign the same [[PerspectiveCamera]] used by your scene so the skybox follows the camera rotation.

#### Example:
```csharp
var skybox = new SkyboxElement(Cubemap.LoadFromFile("~/skybox"));
skybox.Camera = mainCamera;
Root.AddChild(skybox);
```
