# OrthographicCamera

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets.Cameras](Graphics3D)</small>

An orthographic 3D camera with euler orientation and a fixed world-size projection volume.

`public class OrthographicCamera : Camera3D`

Inheritance: Object → [[Camera]] → [[Camera3D]] → OrthographicCamera

## Constructor
|   |   |
| - | - |
| OrthographicCamera(Vector3 position, Vector2 size) | Creates a camera at the given position with the specified orthographic size. |

## Properties
|   |   |
| - | - |
| [Position](OrthographicCamera#position) | Gets or sets the camera position. |
| [Front](OrthographicCamera#front) | Gets or sets the forward direction vector. |
| [Up](OrthographicCamera#up) | Gets or sets the up direction vector. |
| [Pitch](OrthographicCamera#pitch) | Gets or sets the pitch angle in degrees. |
| [Yaw](OrthographicCamera#yaw) | Gets or sets the yaw angle in degrees. |
| [DepthNear](OrthographicCamera#depthnear) | Gets or sets the near clip plane distance. |
| [DepthFar](OrthographicCamera#depthfar) | Gets or sets the far clip plane distance. |

Useful for isometric or 2.5D views where perspective distortion is not desired.
