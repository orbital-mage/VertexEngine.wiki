# FrameBuffer

## Definition
<small>Namespace: [VertexEngine.Common.Rendering](Rendering)</small>

A thin wrapper around an OpenGL framebuffer object (FBO) for off-screen rendering.

`public class FrameBuffer`

## Fields
|   |   |
| - | - |
| [Default](FrameBuffer#default) | The default (screen) framebuffer. |

## Methods
|   |   |
| - | - |
| [Create()](FrameBuffer#create) | Creates a new framebuffer object. |
| [Bind()](FrameBuffer#bind) | Binds this framebuffer for rendering. |
| [AttachTexture(Texture, FramebufferAttachment)](FrameBuffer#attachtexturetexture-framebufferattachment) | Attaches a [[Texture]] as a color or depth attachment. |
| [AttachTexture(Texture2D, FramebufferAttachment)](FrameBuffer#attachtexturetexture2d-framebufferattachment) | Attaches a [[Texture2D]] as a color or depth attachment. |
| [AttachRenderBuffer(RenderBufferObject, FramebufferAttachment)](FrameBuffer#attachrenderbufferrenderbufferobject-framebufferattachment) | Attaches a [[RenderBufferObject]] as a depth/stencil attachment. |
| [CheckStatus()](FrameBuffer#checkstatus) | Validates framebuffer completeness. |

Used by [[SimpleRenderer]] and [[TextureRenderer2D]] to target off-screen render surfaces.
