# Camera2D

## Definition
<small>Namespace: [VertexEngine.Graphics2D.Assets](Graphics2D)</small>

A 2D camera with pan, zoom (Z distance), and Z-axis rotation.

`public class Camera2D : Camera`

Inheritance: Object → [[Camera]] → Camera2D

## Properties
|   |   |
| - | - |
| [Position](Camera2D#position) | Gets or sets the camera position as a `Vector2`. |
| [Distance](Camera2D#distance) | Gets or sets the Z distance (zoom level). |
| [Rotation](Camera2D#rotation) | Gets or sets the rotation in degrees around the Z axis. |

Updates the view and projection matrices automatically when properties change.

Used by [[Element2D]] and [[TextureElement]].
