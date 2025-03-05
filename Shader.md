# Shader 

## Definition
<small>Namespace: [VertexEngine.Common.Assets](Assets)<small>

Represents a compiled shader program.

`public class Shader : IAsset`

Inheritance: Object → Shader

Implements: [[IAsset]]

## Methods
|   |   |
| - | - |
| [Builder()](Shader#builder) | Creates a new [[ShaderBuilder]]. |
| [FromFiles(string fragPath, string vertPath)](Shader#fromfilesstring-fragpath-string-vertpath) | Creates a new [[Shader]] with specified fragment and vertex shader source code. |
| [Use()](Shader#use) | Installs the shader program as part of the current rendering state. |
| [Use(Dictionary<Type, IAsset> currentAssets)](Shader#usedictionarytype-iasset-currentassets) | Installs the shader program as part of the current rendering state. |
| [SetUniform(string name, object boxedData)](Shader#setuniformstring-name-object-boxeddata) | Specifies the value of a uniform variable for this shader program. |