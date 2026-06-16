# IIndexedAsset

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Sets](Sets)</small>

Represents an asset that belongs to a grouping and binds at a specific indexed unit during rendering.

`public interface IIndexedAsset : IComparable`

Implemented by: [[Texture]], [[Light]]

## Properties
|   |   |
| - | - |
| [Grouping](IIndexedAsset#grouping) | Gets the group this asset belongs to. Assets in the same group share unit index ranges. |

### Grouping
Gets the group this asset belongs to. Assets in the same group share unit index ranges (for example, all directional lights share one grouping).

`object Grouping { get; }`

## Methods
|   |   |
| - | - |
| [Use(Dictionary&lt;Type, IAsset&gt; assets, int unit)](IIndexedAsset#usedictionarytype-iasset-assets-int-unit) | Binds this asset at the specified unit index. |

### Use(Dictionary<Type, IAsset> assets, int unit)
Binds this asset at the specified unit index.

`void Use(Dictionary<Type, IAsset> assets, int unit)`
