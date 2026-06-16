# IAsset

## Definition
<small>Namespace: [VertexEngine.Common.Assets](Assets)</small>

Represents an object that modifies the final rendering of an element by applying OpenGL state when activated.

`public interface IAsset`

Implemented by: [[Shader]], [[VertexObject]], [[Transform]], [[Camera]], [[Material]], [[UniformAsset]], [[RenderOptionsAsset]], [[ImmutableAssetSet]], [[Texture]]

## Fields
|   |   |
| - | - |
| [Empty](IAsset#empty) | A no-op asset used as a placeholder when no asset is assigned. |

### Empty
A no-op asset used as a placeholder when no asset is assigned.

`static readonly IAsset Empty { get; }`

## Methods
|   |   |
| - | - |
| [Use(Dictionary<Type, IAsset> currentAssets)](IAsset#usedictionarytype-iasset-currentassets) | Applies this asset to the current OpenGL rendering state. |
| [GetAsset&lt;T&gt;(Dictionary<Type, IAsset> assets)](IAsset#getassettdictionarytype-iasset-assets) | Retrieves a previously activated asset of the given type from the current asset dictionary. |

### Use(Dictionary<Type, IAsset> currentAssets)
Applies this asset to the current OpenGL rendering state. The `currentAssets` dictionary tracks which assets are currently active so that dependent assets (such as [[Transform]] setting uniforms on the active [[Shader]]) can reference them.

`void Use(Dictionary<Type, IAsset> currentAssets)`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| Dictionary&lt;Type, [[IAsset]]&gt; | currentAssets | A dictionary containing the currently active assets, keyed by asset type. |

### GetAsset&lt;T&gt;(Dictionary<Type, IAsset> assets)
Retrieves a previously activated asset of the given type from the current asset dictionary.

`static T? GetAsset<T>(Dictionary<Type, IAsset> assets) where T : IAsset`

##### Parameters:
| Type | Name | Description |
| ---- | ---- | ----------- |
| Dictionary&lt;Type, [[IAsset]]&gt; | assets | The current asset dictionary. |

##### Returns:
| Type | Description |
| ---- | ----------- |
| T? | The asset of type `T` if present; otherwise `default`. |
