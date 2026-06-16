# AssetSetChangedArgs

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Sets](Sets)</small>

Event payload carrying the state of an [[AssetSet]] before a mutation.

`public class AssetSetChangedArgs<T> : EventArgs where T : IIndexedAsset`

Inheritance: EventArgs → AssetSetChangedArgs&lt;T&gt;

## Constructor
|   |   |
| - | - |
| AssetSetChangedArgs(IEnumerable&lt;T&gt; beforeChange) | Initializes args with the collection state before the change. |

## Properties
|   |   |
| - | - |
| [BeforeChange](AssetSetChangedArgs#beforechange) | Gets the assets that were in the set before the change. |

### BeforeChange
Gets the assets that were in the set before the change.

`IEnumerable<T> BeforeChange { get; }`
