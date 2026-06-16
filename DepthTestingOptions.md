# DepthTestingOptions

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Rendering](Rendering)</small>

Configures OpenGL depth testing and depth-buffer write mask.

`public record struct DepthTestingOptions`

## Fields
|   |   |
| - | - |
| [On](DepthTestingOptions#on) | Depth testing enabled with less-than function. |
| [Off](DepthTestingOptions#off) | Depth testing disabled. |
| [MaskOff](DepthTestingOptions#maskoff) | Depth testing enabled but depth writes disabled. |

## Properties
|   |   |
| - | - |
| [Enabled](DepthTestingOptions#enabled) | Gets whether depth testing is enabled. |
| [MaskEnabled](DepthTestingOptions#maskenabled) | Gets whether depth buffer writes are enabled. |
| [DepthFunction](DepthTestingOptions#depthfunction) | Gets the depth comparison function. |

## Methods
|   |   |
| - | - |
| [Use()](DepthTestingOptions#use) | Applies depth testing state to the GL context. |
