# VertexAttribute 

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Mesh](Mesh)<small>

Represents a part of a single vertex in a vertex array, as well as a corresponding shader attribute.

`public record struct VertexAttribute`

Inheritance: Object → VertexAttribute

## Constructor
|   |   |
| - | - |
| [VertexAttribute(string name, ActiveAttribType type)](VertexAttribute#vertexattributestring-name-activeattribtype-type) | Creates a new VertexAtrribute with a specified name and type. |
| [VertexAttribute(string name, VertexAttribPointerType type, int length, bool normalized)](VertexAttribute#vertexattributestring-name-vertexattribpointertype-type-int-length-bool-normalized) | Creates a new VertexAtrribute with a specified name, type and length. |

### VertexAttribute(string name, ActiveAttribType type)
Creates a new VertexAtrribute with a specified [Name](VertexAttribute#name), and sets the [Type](VertexAttribute#type), [Length](VertexAttribute#length), and [Normalized](VertexAttribute#normalized) properties according to the given ActiveAttribType.

### VertexAttribute(string name, VertexAttribPointerType type, int length, bool normalized)
Creates a new VertexAtrribute with [Name](VertexAttribute#name), [Type](VertexAttribute#type), [Length](VertexAttribute#length), and [Normalized](VertexAttribute#normalized) properties.

### Fields
|   |   |
| - | - |
| [Position3D](VertexAttribute#position3d) | |
| [TextureCoordinates2D](VertexAttribute#texturecoordinates2d) | |
| [Normals3D](VertexAttribute#normals3d) | |

### Position3D

### TextureCoordinates2D

### Normals3D

## Properties
|   |   |
| - | - |
| [Name](VertexAttribute#name) | Gets the name of this VertexAttribute. |
| [Type](VertexAttribute#type) | Gets the VertexAttribPointerType of this VertexAttribute. |
| [Length](VertexAttribute#length) | Gets the length of this VertexAttribute. |
| [Normalized](VertexAttribute#normalized) | Gets whether this VertexAttribute is normalized. |

### Name
Gets the name of this VertexAttribute. The attributes name is used to match the vertex data to a shader's defined attributes.

`public string Name { get; }`

### Type
Gets the VertexAttribPointerType of this VertexAttribute. This type is used to set the vertex attributes for a [[VertexObject]]

`public VertexAttribPointerType Type { get; }`

### Length
Gets the length of this VertexAttribute. The attribute length represents attributes consisting of multiple values: vectors. A vec3 shader attributes would have a length of 3.

`public int Length { get; }`

### Normalized
Gets whether this VertexAttribute is normalized. Normalized attributes have their values normalized before being sent to the shader.

`public bool Normalized { get; }`