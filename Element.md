# Element

## Definition
<small>Namespace: [VertexEngine.Common.Elements](Elements)</small>

The base scene graph node that holds a [[VertexObject]], [[Shader]], and child elements.

`public class Element : IElement`

Inheritance: Object → Element

Implements: [[IElement]]

Derived by: [[Element2D]], [[Element3D]]

## Constructor
|   |   |
| - | - |
| Element() | Initializes an element with no vertex data or shader. |
| Element(VertexObject? vertexObject, Shader? shader) | Initializes an element with the given mesh and shader. |

## Properties
|   |   |
| - | - |
| [Children](Element#children) | Gets the child elements. |
| [Parent](Element#parent) | Gets or sets the parent element. |
| [VertexObject](Element#vertexobject) | Gets or sets the element's [[VertexObject]]. |
| [Shader](Element#shader) | Gets or sets the element's [[Shader]]. |
| [RenderOptions](Element#renderoptions) | Gets or sets the element's [[RenderOptions]]. |
| [Priority](Element#priority) | Gets or sets the rendering priority. |

## Methods
|   |   |
| - | - |
| [AddChild(IElement child)](Element#addchildielement-child) | Adds a child and raises [[TreeChangedArgs]]. |
| [AddChildren(...)](Element#addchildren) | Adds multiple children. |
| [RemoveChild(IElement child)](Element#removechildielement-child) | Removes a child and raises [[TreeChangedArgs]]. |
| [Draw()](Element#draw) | Calls [[VertexObject#draw|VertexObject.Draw()]]. |

## Events
|   |   |
| - | - |
| [TreeChanged](Element#treechanged) | Occurs when the element tree structure changes. |
| [AssetsChanged](Element#assetschanged) | Occurs when any asset property changes. |
