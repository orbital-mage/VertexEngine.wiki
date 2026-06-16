# SimpleRenderer

## Definition
<small>Namespace: [VertexEngine.Common.Rendering](Rendering)</small>

A [[TreeRenderer]] that binds a [[FrameBuffer]] and sets the [[Viewport]] before drawing.

`public class SimpleRenderer : TreeRenderer`

Inheritance: [[TreeRenderer]] → SimpleRenderer

## Constructor
|   |   |
| - | - |
| SimpleRenderer(IElement root, Vector2i viewportSize) | Creates a renderer for the given root and viewport size. |

## Properties
|   |   |
| - | - |
| [FrameBuffer](SimpleRenderer#framebuffer) | Gets or sets the framebuffer to render into. Defaults to the screen framebuffer. |
| [ViewportSize](SimpleRenderer#viewportsize) | Gets or sets the viewport dimensions. |

## Methods
|   |   |
| - | - |
| [Draw()](SimpleRenderer#draw) | Binds the framebuffer, sets the viewport, and draws the scene. |
| [Use()](SimpleRenderer#use) | Binds the framebuffer and sets the viewport without drawing. |

Used as the default renderer in [[GameWindow]].
