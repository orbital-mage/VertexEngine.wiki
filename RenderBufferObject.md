# RenderBufferObject

## Definition
<small>Namespace: [VertexEngine.Common.Rendering](Rendering)</small>

A wrapper around an OpenGL renderbuffer for depth or stencil attachments on [[FrameBuffer]] objects.

`public class RenderBufferObject`

## Constructor
|   |   |
| - | - |
| RenderBufferObject() | Creates an uninitialized renderbuffer. |
| RenderBufferObject(RenderbufferStorage storage, Vector2i size) | Creates and allocates a renderbuffer. |

## Methods
|   |   |
| - | - |
| [Bind()](RenderBufferObject#bind) | Binds this renderbuffer. |
| [SetRenderBufferStorage(RenderbufferStorage, Vector2i)](RenderBufferObject#setrenderbufferstoragerenderbufferstorage-vector2i) | Allocates or reallocates storage. |
