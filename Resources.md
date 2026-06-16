# Resources

Shader compilation, model importing, and caching utilities.

## Types
| Type | Description |
| ---- | ----------- |
| [[ShaderBuilder]] | Fluent builder for compiling variant shaders from GLSL files. |
| ShaderAssembler | Internal utility for resolving `#include` directives in GLSL source. |
| [[ModelImporter]] | Assimp-based importer for 3D models and scenes. |
| [[Caches]] | XML file cache for serialized engine data. |
| ShaderDefinitions | Preprocessor definition tokens for shader variants. |

## Resource paths

Resources can be loaded from disk or from embedded engine resources using the `~/` prefix. See [[ResourceUtils]] for path resolution details.

#### Example:
```csharp
var shader = Shader.FromFiles("~/2D/color.frag", "~/2D/shader.vert");
var model = ModelImporter.ImportElementsFromFile("~/my_model.obj");
```
