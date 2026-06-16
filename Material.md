# Material

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Materials](Materials)</small>

A mutable collection of shader uniform values that rebuilds a [[UniformAsset]] whenever values change.

`public class Material : IMaterial, IEnumerable<KeyValuePair<string, object>>`

Inheritance: Object → Material

Implements: [[IMaterial]]

## Constructor
|   |   |
| - | - |
| Material() | Initializes an empty material. |
| Material(IEnumerable&lt;KeyValuePair&lt;string, object&gt;&gt; values) | Initializes a material with the specified uniform values. |

## Properties
|   |   |
| - | - |
| [Values](Material#values) | Gets the dictionary of uniform names and values. |
| [TextureValues](Material#texturevalues) | Gets all texture values in the material. |
| [Asset](Material#asset) | Gets the [[UniformAsset]] snapshot used for rendering. |
| [this[string name]](Material#thisstring-name) | Gets or sets a uniform value by name. |

## Methods
|   |   |
| - | - |
| [Add(string name, object value)](Material#addstring-name-object-value) | Adds or updates a uniform value. |
| [Use(Dictionary&lt;Type, IAsset&gt; currentAssets)](Material#usedictionarytype-iasset-currentassets) | Applies all uniform values to the active shader. |

### Use(Dictionary<Type, IAsset> currentAssets)
Applies all uniform values to the active [[Shader]] via the material's [[UniformAsset]].

`void Use(Dictionary<Type, IAsset> currentAssets)`

## Events
|   |   |
| - | - |
| [ValuesChanged](Material#valueschanged) | Occurs when any uniform value changes. |

#### Example:
```csharp
var element = new Element2D(Shapes.Square)
{
    Material = { { MaterialUniforms.Color, Vector3.UnitX } }
};
```
