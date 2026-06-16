# TreeChangedArgs

## Definition
<small>Namespace: [VertexEngine.Common.Elements](Elements)</small>

Event payload describing elements added to or removed from the scene tree.

`public class TreeChangedArgs : EventArgs`

Inheritance: EventArgs → TreeChangedArgs

## Properties
|   |   |
| - | - |
| [AddedElements](TreeChangedArgs#addedelements) | Gets the set of elements that were added. |
| [RemovedElements](TreeChangedArgs#removedelements) | Gets the set of elements that were removed. |

## Methods
|   |   |
| - | - |
| [Added(params IElement[] elements)](TreeChangedArgs#addedparams-ielement-elements) | Creates args for added elements. |
| [Added(IEnumerable&lt;IElement&gt; elements)](TreeChangedArgs#addedienumerableielement-elements) | Creates args for added elements. |
| [Removed(params IElement[] elements)](TreeChangedArgs#removedparams-ielement-elements) | Creates args for removed elements. |
| [Removed(IEnumerable&lt;IElement&gt; elements)](TreeChangedArgs#removedienumerableielement-elements) | Creates args for removed elements. |
