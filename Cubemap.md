# Cubemap

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets](Graphics3D)</small>

A cube map texture with six faces, used for skyboxes and environment mapping.

`public class Cubemap : Texture`

Inheritance: Object → [[Texture]] → Cubemap

## Methods
|   |   |
| - | - |
| [FromDirectory(string directory)](Cubemap#fromdirectorystring-directory) | Loads a cubemap from a directory containing face images named right, left, top, bottom, front, back. |
| [FromFiles(IEnumerable&lt;string&gt; files)](Cubemap#fromfilesienumerablestring-files) | Loads a cubemap from six image file paths in face order. |
| [Empty(Vector2i size, ...)](Cubemap#emptyvector2i-size) | Creates an empty cubemap with the given face dimensions. |

Used by [[SkyboxElement]] and bound as the `cubemap` material uniform.

#### Example:
```csharp
var skybox = new SkyboxElement(Cubemap.FromDirectory("~/skybox/"));
```
