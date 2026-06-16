# AssetSet

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Sets](Sets)</small>

A mutable collection of indexed assets that rebuilds an [[ImmutableAssetSet]] snapshot whenever the collection changes.

`public class AssetSet<T> : IEnumerable<T> where T : IIndexedAsset`

Inheritance: Object → AssetSet&lt;T&gt;

## Properties
|   |   |
| - | - |
| [Assets](AssetSet#assets) | Gets all assets in the set. |
| [Asset](AssetSet#asset) | Gets the immutable snapshot used for rendering. |

### Assets
Gets all assets currently in the set.

`IEnumerable<T> Assets { get; }`

### Asset
Gets the [[ImmutableAssetSet]] snapshot that binds all assets during rendering.

`ImmutableAssetSet<T> Asset { get; }`

## Methods
|   |   |
| - | - |
| [Add(T? asset)](AssetSet#addt-asset) | Adds an asset to the set. |
| [AddRange(IEnumerable&lt;T&gt; range)](AssetSet#addrangeienumerablet-range) | Adds multiple assets to the set. |
| [Remove(T? asset)](AssetSet#removet-asset) | Removes an asset from the set. |
| [RemoveRange(IEnumerable&lt;T&gt; range)](AssetSet#removerangeienumerablet-range) | Removes multiple assets from the set. |
| [Clear()](AssetSet#clear) | Removes all assets from the set. |
| [Count(object group)](AssetSet#countobject-group) | Returns the number of assets in a grouping. |

## Events
|   |   |
| - | - |
| [AssetsChanged](AssetSet#assetschanged) | Occurs when the set is modified. |

### AssetsChanged
Occurs when the set is modified.

`event EventHandler<AssetSetChangedArgs<T>> AssetsChanged`

#### Example:
```csharp
element3D.Textures.Add(myTexture);
element3D.Lights.Add(directionalLight);
```
