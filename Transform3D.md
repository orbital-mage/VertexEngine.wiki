# Transform3D

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets](Graphics3D)</small>

A 3D transform exposing position, scale, and rotation as properties backed by a TRS model matrix.

`public class Transform3D : Transform`

Inheritance: Object → [[Transform]] → Transform3D

## Properties
|   |   |
| - | - |
| [Position](Transform3D#position) | Gets or sets the world position as a `Vector3`. |
| [Scale](Transform3D#scale) | Gets or sets the scale as a `Vector3`. |
| [Rotation](Transform3D#rotation) | Gets or sets the rotation as a `Quaternion`. |

The model matrix is rebuilt whenever any property changes. Raises [[Transform#transformchanged|TransformChanged]].

Used by [[Element3D]] via local and global transform managers.

#### Example:
```csharp
element.LocalTransform.Position = new Vector3(1, 0, 0);
element.LocalTransform.Rotation = Quaternion.FromAxisAngle(Vector3.UnitY, MathHelper.PiOver4);
```
