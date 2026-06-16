# Shapes

## Definition
<small>Namespace: [VertexEngine.Common.Utils](Utils)</small>

Prebuilt primitive [[VertexObject]] assets for common geometry.

`public static class Shapes`

## Fields
|   |   |
| - | - |
| [Square](Shapes#square) | A unit quad in the XY plane with position, UV, and normal attributes. |
| [Cube](Shapes#cube) | A unit cube loaded from the embedded `cube.obj` resource. |
| [Sphere](Shapes#sphere) | A unit sphere loaded from the embedded `sphere.obj` resource. |

#### Example:
```csharp
var square = new Element2D(Shapes.Square);
var cube = new Element3D(Shapes.Cube);
```

**Note:** `Cube` and `Sphere` are loaded via Assimp at type initialization. On Linux systems with glibc 2.34+, AssimpNet may require a `libdl.so` symlink — see the project README for details.
