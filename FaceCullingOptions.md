# FaceCullingOptions

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Rendering](Rendering)</small>

Configures OpenGL face culling mode and front-face winding direction.

`public record struct FaceCullingOptions`

## Fields
|   |   |
| - | - |
| [Off](FaceCullingOptions#off) | Face culling disabled. |
| [On](FaceCullingOptions#on) | Back faces culled, counter-clockwise front face. |
| [CullFront](FaceCullingOptions#cullfront) | Front faces culled, counter-clockwise front face. |

## Properties
|   |   |
| - | - |
| [Enabled](FaceCullingOptions#enabled) | Gets whether face culling is enabled. |
| [CullMode](FaceCullingOptions#cullmode) | Gets which faces are culled. |
| [FrontDirection](FaceCullingOptions#frontdirection) | Gets the winding order that defines front faces. |

## Methods
|   |   |
| - | - |
| [Use()](FaceCullingOptions#use) | Applies face culling state to the GL context. |
