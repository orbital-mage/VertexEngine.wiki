# Camera

## Definition
<small>Namespace: [VertexEngine.Common.Assets](Assets)</small>

Abstract base class for cameras that supply view and projection matrices as shader uniforms.

`public abstract class Camera : IAsset`

Inheritance: Object → Camera

Implements: [[IAsset]]

Derived by: [[Camera2D]], [[TextCamera]], [[Camera3D]], [[PerspectiveCamera]], [[OrthographicCamera]]

## Properties
|   |   |
| - | - |
| [ViewMatrix](Camera#viewmatrix) | Gets or sets the view matrix. |
| [ProjectionMatrix](Camera#projectionmatrix) | Gets or sets the projection matrix. |
| [ViewPosition](Camera#viewposition) | Gets or sets the camera's position in world space. |

### ViewMatrix
Gets or sets the view matrix applied as the `view` uniform.

`Matrix4 ViewMatrix { get; set; }`

### ProjectionMatrix
Gets or sets the projection matrix applied as the `projection` uniform.

`Matrix4 ProjectionMatrix { get; set; }`

### ViewPosition
Gets or sets the camera's position in world space, applied as the `viewPos` uniform.

`Vector3 ViewPosition { get; protected set; }`

## Methods
|   |   |
| - | - |
| [Use(Dictionary&lt;Type, IAsset&gt; currentAssets)](Camera#usedictionarytype-iasset-currentassets) | Sets view, projection, and view-position uniforms on the active [[Shader]]. |

### Use(Dictionary<Type, IAsset> currentAssets)
Sets `view`, `projection`, and `viewPos` uniforms on the active [[Shader]].

`void Use(Dictionary<Type, IAsset> currentAssets)`
