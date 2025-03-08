# Transform

## Definition
<sup>Namespace: [VertexEngine.Common.Assets](Assets)</sup>

Represents a 4x4 transformation matrix to multiply every vertex position of an element by.

```csharp
public abstract class Transform : IAsset
```

Inheritance: Object → Transform

Implements: [[IAsset]]

## Properties
|   |   |
| - | - |
| [Matrix](Transform#matrix) | Gets or sets the transformation matrix. |

### Matrix
Gets or sets the transformation matrix.

Type: [Matrix4](https://opentk.net/api/OpenTK.Mathematics.Matrix4.html)

```csharp
public Matrix4 Matrix { get; set; }
```

## Methods
|   |   |
| - | - |
| [Use(Dictionary<Type, IAsset> currentAssets)](Transform#usedictionarytype-iasset-currentassets) | Sets the transformation matrix as a uniform value. |

### Use(Dictionary<Type, IAsset> currentAssets)
Sets the transformation matrix as a uniform value for the current shader.

```csharp
public void Use(Dictionary<Type, IAsset> currentAssets)
```

#### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| Dictionary<Type, [[IAsset]]> | currentAssets | A dictionary containing the currently used assets. |\

## Events
|   |   |
| - | - |
| [TransformChanged](Transform#transformchanged) | Occurs whenever the transformation matrix changes. |

### TransformChanged
Occurs whenever the transformation matrix changes.

```csharp
public event EventHandler? TransformChanged;
```