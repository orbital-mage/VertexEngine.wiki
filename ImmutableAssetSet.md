# ImmutableAssetSet

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Sets](Sets)</small>

An immutable snapshot of indexed assets that binds each asset to a texture or light unit when used during rendering.

`public sealed class ImmutableAssetSet<T> : IAsset where T : IIndexedAsset`

Inheritance: Object → ImmutableAssetSet&lt;T&gt;

Implements: [[IAsset]]

## Constructor
|   |   |
| - | - |
| ImmutableAssetSet(IEnumerable&lt;T&gt; assets) | Creates a snapshot from the given assets. |

## Properties
|   |   |
| - | - |
| [Assets](ImmutableAssetSet#assets) | Gets the immutable set of assets. |

### Assets
Gets the immutable set of assets.

`ImmutableHashSet<T> Assets { get; }`

## Methods
|   |   |
| - | - |
| [Use(Dictionary&lt;Type, IAsset&gt; currentAssets)](ImmutableAssetSet#usedictionarytype-iasset-currentassets) | Binds each asset at its assigned unit index. |
| [GetUnit(T resource)](ImmutableAssetSet#getunitt-resource) | Gets the unit index assigned to a specific asset. |

### Use(Dictionary<Type, IAsset> currentAssets)
Binds each asset at its assigned unit index, grouping assets by their [[IIndexedAsset#grouping|Grouping]] value.

`void Use(Dictionary<Type, IAsset> currentAssets)`
