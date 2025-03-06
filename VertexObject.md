# VertexObject 

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Mesh](Mesh)<small>

Represents an array of vertices, or points, that constitute an object in space. 
The vertices can include more information than just their position in space: normals, texture coordinates, vertex colors, etc.

`public class VertexObject : IAsset`

Inheritance: Object → VertexObject

Implements: [[IAsset]]

## Fields
|   |   |
| - | - |
| [Empty](VertexObject#empty) | A default VertexObject with no vertex data |

### Empty
A default VertexObject with no vertex data

`public static readonly VertexObject Empty { get; }`

## Methods
|   |   |
| - | - |
| [From(float[] vertices, VertexAttribute[] attributes)](VertexObject#fromfloat-vertices-vertexattribute-attributes) | Creates a new VertexObject. |
| [From(float[] vertices, VertexAttribute[] attributes, PrimitiveType primitiveType)](VertexObject#fromfloat-vertices-vertexattribute-attributes-primitivetype-primitivetype) | Creates a new VertexObject. |
| [From(float[] vertices, uint[]? indices, VertexAttribute[] attributes)](VertexObject#fromfloat-vertices-uint-indices-vertexattribute-attributes) | Creates a new VertexObject. |
| [From(float[] vertices, uint[]? indices, VertexAttribute[] attributes, PrimitiveType primitiveType)](VertexObject#fromfloat-vertices-uint-indices-vertexattribute-attributes-primitivetype-primitivetype) | Creates a new VertexObject. |
| [Use(Dictionary<Type, IAsset> currentAssets)](VertexObject#usedictionarytype-iasset-currentassets) | Bind the VertexObject buffers as part of the rendering state. |
| [Draw()](VertexObject#draw) | Render the currently bound vertex object. |

### From(float[] vertices, VertexAttribute[] attributes)
Creates a new VertexObject from an array of vertices, and an array of [[VertexAttribute]]s to specify what data they contain.
This creates a VertexObject with no indices, with a PrimitiveType of `PrimitiveType.Triangles`

`public static VertexObject From(float[] vertices, VertexAttribute[] attributes)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| float[] | vertices | The raw vertex data. |
| [[VertexAttribute]][] | attributes | An array specifying what data each vertex represents. |

##### Returns:
| Type | Description |
| ---- | ----------- |
| VertexObject | A new instance of VertexObject with the specified data |

#### Example:
This example create a vertex object with vertices forming a triangle, where each vertex contains a position in 3D space and a 3D normal vector.

```csharp
var vertices = [
1f, 1f, 0f, 0f, 0f, -1f,
1f, -1f, 0f, 0f, 0f, -1f,
-1f, -1f, 0f, 0f, 0f, -1f
];

var attributes = [ VertexAttribute.Position3D, VertexAttribute.Normals3D ];

var vertexObject = VertexObject.From(vertices, attributes);
```

### From(float[] vertices, VertexAttribute[] attributes, PrimitiveType primitiveType)
Creates a new VertexObject from an array of vertices, an array of [[VertexAttribute]]s to specify what data they contain, and a PrimitiveType to pass to the GL.DrawArrays() or GL.DrawElements() methods.
This creates a VertexObject with no indices.

`public static VertexObject From(float[] vertices, VertexAttribute[] attributes, PrimitiveType primitiveType)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| float[] | vertices | The raw vertex data. |
| [[VertexAttribute]][] | attributes | An array specifying what data each vertex represents. |
| PrimitiveType | primitiveType | The primitive type to use for drawing the vertices. |

##### Returns:
| Type | Description |
| ---- | ----------- |
| VertexObject | A new instance of VertexObject with the specified data |

#### Example:
This example create a vertex object with vertices forming a triangle, where each vertex contains a position in 3D space and a 3D normal vector.

```csharp
var vertices = [
1f, 1f, 0f, 0f, 0f, -1f,
1f, -1f, 0f, 0f, 0f, -1f,
-1f, -1f, 0f, 0f, 0f, -1f
];

var attributes = [ VertexAttribute.Position3D, VertexAttribute.Normals3D ];

var primitiveType = PrimitiveType.Triangles;

var vertexObject = VertexObject.From(vertices, attributes, primitiveType);
```

### From(float[] vertices, uint[]? indices, VertexAttribute[] attributes)
Creates a new VertexObject from an array of vertices, an array of indices specifying the order with which to draw the vertices, and an array of [[VertexAttribute]]s to specify what data they contain. This create a VertexObject with a PrimitiveType of `PrimitiveType.Triangles`.

`public static VertexObject From(float[] vertices, uint[]? indices, VertexAttribute[] attributes)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| float[] | vertices | The raw vertex data. |
| uint[] | indices | An array of indices, referencing the vertices of the vertex array |
| [[VertexAttribute]][] | attributes | An array specifying what data each vertex represents. |

##### Returns:
| Type | Description |
| ---- | ----------- |
| VertexObject | A new instance of VertexObject with the specified data |

#### Example:
This example create a vertex object with vertices forming a square, where each vertex contains a position in 3D space and a 3D normal vector.

```csharp
var vertices = [
1f, 1f, 0f, 0f, 0f, -1f,
1f, -1f, 0f, 0f, 0f, -1f,
-1f, -1f, 0f, 0f, 0f, -1f,
-1f, 1f, 0f, 0f, 0f, -1f
];

var indices = [
0, 1, 3,
1, 2, 3
];

var attributes = [ VertexAttribute.Position3D, VertexAttribute.Normals3D ];

var vertexObject = VertexObject.From(vertices, indices, attributes);
```

### From(float[] vertices, uint[]? indices, VertexAttribute[] attributes, PrimitiveType primitiveType)
Creates a new VertexObject from an array of vertices, an array of indices specifying the order with which to draw the vertices, an array of [[VertexAttribute]]s to specify what data they contain, and a PrimitiveType to pass to the GL.DrawArrays() or GL.DrawElements() methods.

`public static VertexObject From(float[] vertices, uint[]? indices, VertexAttribute[] attributes, PrimitiveType primitiveType)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| float[] | vertices | The raw vertex data. |
| uint[] | indices | An array of indices, referencing the vertices of the vertex array |
| [[VertexAttribute]][] | attributes | An array specifying what data each vertex represents. |
| PrimitiveType | primitiveType | The primitive type to use for drawing the vertices. |

##### Returns:
| Type | Description |
| ---- | ----------- |
| VertexObject | A new instance of VertexObject with the specified data |

#### Example:
This example create a vertex object with vertices forming a square, where each vertex contains a position in 3D space and a 3D normal vector.

```csharp
var vertices = [
1f, 1f, 0f, 0f, 0f, -1f,
1f, -1f, 0f, 0f, 0f, -1f,
-1f, -1f, 0f, 0f, 0f, -1f,
-1f, 1f, 0f, 0f, 0f, -1f
];

var indices = [
0, 1, 3,
1, 2, 3
];

var attributes = [ VertexAttribute.Position3D, VertexAttribute.Normals3D ];

var primitiveType = PrimitiveType.Triangles;

var vertexObject = VertexObject.From(vertices, indices, attributes, primitiveType);
```

### Use(Dictionary<Type, IAsset> currentAssets)
Bind the VertexObject buffers as part of the rendering state.

`public void Use(Dictionary<Type, IAsset> currentAssets)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| Dictionary<Type, [[IAsset]]> | currentAssets | A dictionary containing the currently used assets. |

### Draw()
Render the currently bound vertex object with this objects' vertex count or indices. Uses the GL.DrawElements() method if this objects ha an index array, or GL.DrawArrays() otherwise.

`public void Draw()`