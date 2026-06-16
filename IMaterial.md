# IMaterial

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Materials](Materials)</small>

Represents a collection of named shader uniform values and textures that can be bound during rendering.

`public interface IMaterial : IEnumerable<KeyValuePair<string, object>>`

Implemented by: [[Material]]

## Properties
|   |   |
| - | - |
| [Values](IMaterial#values) | Gets the dictionary of uniform names and values. |
| [TextureValues](IMaterial#texturevalues) | Gets all texture values in the material. |
| [Asset](IMaterial#asset) | Gets the [[UniformAsset]] snapshot used for rendering. |
| [this[string name]](IMaterial#thisstring-name) | Gets or sets a uniform value by name. |

### Values
Gets the dictionary of uniform names and values.

`Dictionary<string, object> Values { get; }`

### TextureValues
Gets all [[Texture]] values contained in the material.

`IEnumerable<Texture> TextureValues { get; }`

### Asset
Gets the [[UniformAsset]] snapshot that applies all uniform values to the active [[Shader]].

`UniformAsset Asset { get; }`

### this[string name]
Gets or sets a uniform value by name.

`object this[string name] { get; set; }`

## Methods
|   |   |
| - | - |
| [Add(string name, object value)](IMaterial#addstring-name-object-value) | Adds or updates a uniform value. |

### Add(string name, object value)
Adds or updates a uniform value.

`void Add(string name, object value)`

## Events
|   |   |
| - | - |
| [ValuesChanged](IMaterial#valueschanged) | Occurs when any uniform value changes. |

### ValuesChanged
Occurs when any uniform value changes.

`event EventHandler<MaterialChangeArgs> ValuesChanged`
