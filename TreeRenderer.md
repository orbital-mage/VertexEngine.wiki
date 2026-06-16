# TreeRenderer

## Definition
<small>Namespace: [VertexEngine.Common.Rendering](Rendering)</small>

Organizes elements into an asset-sorted render tree and draws the scene each frame.

`public class TreeRenderer`

Derived by: [[SimpleRenderer]], [[ShadowMapRenderer]]

## Constructor
|   |   |
| - | - |
| TreeRenderer(IElement root) | Creates a renderer for the given scene root. |

## Properties
|   |   |
| - | - |
| [Root](TreeRenderer#root) | Gets or sets the scene root element. |
| [BackgroundColor](TreeRenderer#backgroundcolor) | Gets or sets the clear color applied before drawing. |

## Methods
|   |   |
| - | - |
| [Draw()](TreeRenderer#draw) | Clears the framebuffer and draws all elements via the render tree. |
| [UpdateTree()](TreeRenderer#updatetree) | Rebuilds the render tree when elements or assets have changed. |

## Render tree structure

Elements are bucketed by [[PriorityDictionary]] (render priority), then nested [[AssetDictionary]] branches keyed by shared assets in this order:

1. [[RenderOptions]]
2. [[Shader]]
3. [[Camera]]
4. [[VertexObject]]
5. Textures
6. Lights
7. [[Material]]
8. [[Transform]]

Elements sharing the same asset at each level are batched together, minimizing OpenGL state changes.

Called automatically by [[GameWindow]] each frame: `UpdateTree()` in `OnUpdateFrame`, `Draw()` in `OnDraw`.
