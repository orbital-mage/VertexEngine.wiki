# Element3D

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Elements](Graphics3D)</small>

The core 3D scene element with configurable shaders, 3D transform, camera, materials, textures, and lights.

`public class Element3D : Element, ITransformElement<Transform3D>, ICameraElement<Camera3D>, IShader3DElement`

Inheritance: Object → [[Element]] → Element3D

## Constructor
|   |   |
| - | - |
| Element3D() | Initializes an empty 3D element. |
| Element3D(VertexObject vertexObject) | Initializes with the given mesh and default 3D lit shader. |

## Properties
|   |   |
| - | - |
| [VertexShader](Element3D#vertexshader) | Gets or sets the vertex shader source file path. |
| [FragmentShader](Element3D#fragmentshader) | Gets or sets the fragment shader source file path. |
| [IsShaderValid](Element3D#isshadervalid) | Gets whether the current shader compiled successfully. |
| [LocalTransform](Element3D#localtransform) | Gets or sets the local [[Transform3D]]. |
| [GlobalTransform](Element3D#globaltransform) | Gets or sets the global [[Transform3D]]. |
| [Camera](Element3D#camera) | Gets or sets the [[Camera3D]]. |
| [Material](Element3D#material) | Gets or sets the [[Material]]. |
| [Textures](Element3D#textures) | Gets the texture [[AssetSet]]. |
| [Lights](Element3D#lights) | Gets the [[AssetSet]] of [[Light]] instances affecting this element. |

Changing shader source paths triggers recompilation via [[Shader3DManager]].

#### Example:
```csharp
var cube = new Element3D(Shapes.Cube)
{
    Camera = new PerspectiveCamera(Vector3.UnitZ * 3, aspectRatio),
    Material = { { MaterialUniforms.Diffuse3, Vector3.One } }
};

cube.Lights.Add(new DirectionalLight { Direction = Vector3.UnitY });
Root.AddChild(cube);
```
