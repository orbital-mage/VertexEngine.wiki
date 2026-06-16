# TextCamera

## Definition
<small>Namespace: [VertexEngine.Graphics2D.Assets](Graphics2D)</small>

An orthographic camera aligned to pixel coordinates with the origin at the top-left corner.

`public class TextCamera : Camera`

Inheritance: Object → [[Camera]] → TextCamera

## Constructor
|   |   |
| - | - |
| TextCamera() | Creates a text camera sized to the current window. |

The projection maps `(0, 0)` to the top-left of the window and `(width, height)` to the bottom-right, making it ideal for HUD and text rendering.

Used by [[TextElement]].
