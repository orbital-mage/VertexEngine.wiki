# Shader 

## Definition
<sup>Namespace: [VertexEngine.Common.Assets](Assets)</sup>

Represents a compiled shader program.

```csharp
public class Shader : IAsset
```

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

### Builder()
Creates a new [[ShaderBuilder]].

`public static ShaderBuilder Builder()`

##### Returns:
| Type | Description |
| ---- | ----------- |
| [[ShaderBuilder]] | A new instance of [[ShaderBuilder]] |

### FromFiles(string fragPath, string vertPath)
Creates a new [[Shader]] with specified fragment and vertex shader source code.

`public static Shader FromFiles(string fragPath, string vertPath)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| string | fragPath | The relative or absolute path to a source code file, to compile for the fragment shader. |
| string | vertPath | The relative or absolute path to a source code file, to compile for the vertex shader. |

##### Returns:
| Type | Description |
| ---- | ----------- |
| [[Shader]] | A newly compiled shader with the specified source code |

### Use()
Installs the shader program as part of the current rendering state.

`public void Use()`

### Use(Dictionary<Type, IAsset> currentAssets)
Installs the shader program as part of the current rendering state.

`public void Use(Dictionary<Type, IAsset> currentAssets)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| Dictionary<Type, [[IAsset]]> | currentAssets | A dictionary containing the currently used assets. |

### SetUniform(string name, object boxedData)
Specifies the value of a uniform variable for this shader program.

Supports values of the following types: bool, int, float, double, [Vector2](https://opentk.net/api/OpenTK.Mathematics.Vector2.html), [Vector3](https://opentk.net/api/OpenTK.Mathematics.Vector3.html), [Vector4](https://opentk.net/api/OpenTK.Mathematics.Vector4.html), [Matrix2](https://opentk.net/api/OpenTK.Mathematics.Matrix2.html), [Matrix4](https://opentk.net/api/OpenTK.Mathematics.Matrix4.html), int[], [Matrix4](https://opentk.net/api/OpenTK.Mathematics.Matrix4.html)[]

`public void SetUniform(string name, object boxedData)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| string | name | The name of the uniform variable to set. |
| object | boxedData | The value of the uniform variable to set. |