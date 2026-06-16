# RenderOptionsAsset

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Rendering](Rendering)</small>

An immutable snapshot of all render options that applies each sub-option's OpenGL state when used.

`public readonly record struct RenderOptionsAsset : IAsset`

Implements: [[IAsset]]

## Constructor
|   |   |
| - | - |
| RenderOptionsAsset(DepthTestingOptions, StencilTestingOptions, BlendingOptions, FaceCullingOptions) | Creates a snapshot from the given option values. |

## Methods
|   |   |
| - | - |
| [Use()](RenderOptionsAsset#use) | Applies all render options to the GL context. |
| [Use(Dictionary&lt;Type, IAsset&gt; currentAssets)](RenderOptionsAsset#usedictionarytype-iasset-currentassets) | Applies all render options to the GL context. |

### Use()
Applies depth testing, stencil testing, blending, and face culling options to the current OpenGL context.

`void Use()`
