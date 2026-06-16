# UniformAsset

## Definition
<small>Namespace: [VertexEngine.Common.Assets](Assets)</small>

An immutable wrapper around a dictionary of uniform names and values that applies them to the active [[Shader]].

`public class UniformAsset : IAsset`

Inheritance: Object → UniformAsset

Implements: [[IAsset]]

## Constructor
|   |   |
| - | - |
| UniformAsset(Dictionary&lt;string, object&gt; uniforms) | Creates a uniform asset from the given name-value pairs. |

## Methods
|   |   |
| - | - |
| [Use(Dictionary&lt;Type, IAsset&gt; currentAssets)](UniformAsset#usedictionarytype-iasset-currentassets) | Sets all uniform values on the active shader. |

### Use(Dictionary<Type, IAsset> currentAssets)
Sets all uniform values on the active [[Shader]], resolving [[Texture]] values to their assigned texture unit indices.

`void Use(Dictionary<Type, IAsset> currentAssets)`
