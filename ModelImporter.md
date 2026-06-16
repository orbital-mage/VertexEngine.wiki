# ModelImporter

## Definition
<small>Namespace: [VertexEngine.Common.Resources.Models](Resources)</small>

Static methods for importing 3D models and scenes using Assimp.

`public static class ModelImporter`

## Methods
|   |   |
| - | - |
| [ImportElementsFromFile(string file)](ModelImporter#importelementsfromfilestring-file) | Imports a model file as an [[Element3D]] hierarchy. |
| [ImportElementsFromFile(string file, Element3D root, PostProcessSteps)](ModelImporter#importelementsfromfilestring-file-element3d-root-postprocesssteps) | Imports a model into an existing [[Element3D]] root. |
| [ImportMaterialsFromFile(string file, PostProcessSteps)](ModelImporter#importmaterialsfromfilestring-file-postprocesssteps) | Imports materials from a model file. |
| [ImportVertexObjectFromFile(string file, PostProcessSteps)](ModelImporter#importvertexobjectfromfilestring-file-postprocesssteps) | Imports a single [[VertexObject]] from a model file. |
| [ImportVertexObjectsFromFile(string file, PostProcessSteps)](ModelImporter#importvertexobjectsfromfilestring-file-postprocesssteps) | Imports all meshes as [[VertexObject]] arrays. |
| [ReadSceneFromFile(string file, PostProcessSteps)](ModelImporter#readscenefromfilestring-file-postprocesssteps) | Reads a raw Assimp scene from a file. |
| [ReadSceneFromStream(Stream stream, PostProcessSteps, string? formatHint)](ModelImporter#readscenefromstreamstream-stream-postprocesssteps-string-formathint) | Reads a raw Assimp scene from a stream. |

#### Example:
```csharp
var model = ModelImporter.ImportElementsFromFile("~/character.obj");
Root.AddChild(model);
```
