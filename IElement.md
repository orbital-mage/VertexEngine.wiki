# IElement

## Definition
<small>Namespace: [VertexEngine.Common.Elements](Elements)</small>

Represents a node in the scene graph that holds renderable assets and child elements.

`public interface IElement`

Implemented by: [[Element]], [[Element2D]], [[Element3D]], [[TextElement]], [[TextureElement]], [[SkyboxElement]]

## Properties
|   |   |
| - | - |
| [Children](IElement#children) | Gets the child elements. |
| [Parent](IElement#parent) | Gets or sets the parent element. |
| [Shader](IElement#shader) | Gets or sets the element's [[Shader]]. |
| [VertexObject](IElement#vertexobject) | Gets or sets the element's [[VertexObject]]. |
| [RenderOptions](IElement#renderoptions) | Gets or sets the element's [[RenderOptions]]. |
| [Priority](IElement#priority) | Gets the rendering priority. Lower values render first. |

## Methods
|   |   |
| - | - |
| [AddChild(IElement child)](IElement#addchildielement-child) | Adds a child element. |
| [AddChildren(IEnumerable&lt;IElement&gt; children)](IElement#addchildrenienumerableielement-children) | Adds multiple child elements. |
| [AddChildren(params IElement[] children)](IElement#addchildrenparams-ielement-children) | Adds multiple child elements. |
| [RemoveChild(IElement child)](IElement#removechildielement-child) | Removes a child element. |
| [Draw()](IElement#draw) | Draws this element's [[VertexObject]]. |
| [FlattenTree(IElement element)](IElement#flattentreeielement-element) | Returns all elements in the tree rooted at the given element. |

## Events
|   |   |
| - | - |
| [TreeChanged](IElement#treechanged) | Occurs when elements are added to or removed from the tree. |
| [AssetsChanged](IElement#assetschanged) | Occurs when any render asset on this element changes. |
