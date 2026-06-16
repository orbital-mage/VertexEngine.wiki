# UniformUtils

## Definition
<small>Namespace: [VertexEngine.Common.Assets](Assets)</small>

Internal utility methods for applying uniform dictionaries to the active [[Shader]], including texture unit index resolution.

`internal static class UniformUtils`

## Methods
|   |   |
| - | - |
| SetUniforms(Dictionary&lt;Type, IAsset&gt; currentAssets, Dictionary&lt;string, object&gt; uniforms) | Sets uniform values on the active shader. |
| SetIndexedUniforms(Dictionary&lt;Type, IAsset&gt; currentAssets, Dictionary&lt;string, object&gt; uniforms, ImmutableAssetSet&lt;Texture&gt; textures) | Sets uniform values with texture unit indices resolved from an [[ImmutableAssetSet]]. |

These methods are used internally by [[UniformAsset]] and [[Material]] to push uniform data to OpenGL. Texture-typed values are automatically converted to their assigned sampler unit index.
