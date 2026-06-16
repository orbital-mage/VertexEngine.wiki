# ShaderBuilder

## Definition
<small>Namespace: [VertexEngine.Common.Resources](Resources)</small>

Fluent builder that loads, preprocesses, and compiles [[Shader]] instances from GLSL file paths with optional preprocessor definitions.

`public class ShaderBuilder`

## Methods
|   |   |
| - | - |
| [Builder()](ShaderBuilder#builder) | Creates a new builder instance. |
| [SetFragmentShader(string path)](ShaderBuilder#setfragmentshaderstring-path) | Sets the fragment shader source file. |
| [SetVertexShader(string path)](ShaderBuilder#setvertexshaderstring-path) | Sets the vertex shader source file. |
| [SetGeometryShader(string path)](ShaderBuilder#setgeometryshaderstring-path) | Sets the geometry shader source file. |
| [AddDefinition(string name, string value)](ShaderBuilder#adddefinitionstring-name-string-value) | Adds a `#define` preprocessor directive. |
| [AddDefinition(string name, int value)](ShaderBuilder#adddefinitionstring-name-int-value) | Adds a numeric `#define` preprocessor directive. |
| [Build()](ShaderBuilder#build) | Compiles and returns the [[Shader]], using the cache when available. |

#### Example:
```csharp
var shader = Shader.Builder()
    .SetFragmentShader("~/3D/shader.frag")
    .SetVertexShader("~/3D/shader.vert")
    .AddDefinition("NUM_DIR_LIGHTS", 2)
    .Build();
```
