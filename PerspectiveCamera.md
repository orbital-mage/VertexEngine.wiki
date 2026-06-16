# PerspectiveCamera

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets.Cameras](Graphics3D)</small>

An FPS-style perspective camera with euler yaw/pitch orientation and a perspective projection matrix.

`public class PerspectiveCamera : Camera3D`

Inheritance: Object → [[Camera]] → [[Camera3D]] → PerspectiveCamera

## Constructor
|   |   |
| - | - |
| PerspectiveCamera(Vector3 position, float aspectRatio) | Creates a camera at the given position with the specified aspect ratio. |

## Properties
|   |   |
| - | - |
| [Position](PerspectiveCamera#position) | Gets or sets the camera position. |
| [Front](PerspectiveCamera#front) | Gets or sets the forward direction vector. |
| [Up](PerspectiveCamera#up) | Gets or sets the up direction vector. |
| [Right](PerspectiveCamera#right) | Gets or sets the right direction vector. |
| [Pitch](PerspectiveCamera#pitch) | Gets or sets the pitch angle in degrees. |
| [Yaw](PerspectiveCamera#yaw) | Gets or sets the yaw angle in degrees. |
| [Fov](PerspectiveCamera#fov) | Gets or sets the vertical field of view in degrees. |
| [DepthNear](PerspectiveCamera#depthnear) | Gets or sets the near clip plane distance. |
| [DepthFar](PerspectiveCamera#depthfar) | Gets or sets the far clip plane distance. |

View and projection matrices are updated automatically when any property changes.

#### Example:
```csharp
var camera = new PerspectiveCamera(Vector3.Zero, (float)windowSize.X / windowSize.Y)
{
    Pitch = -20f,
    Yaw = 45f,
    Fov = 70f
};
```
