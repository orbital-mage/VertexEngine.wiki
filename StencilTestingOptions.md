# StencilTestingOptions

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Rendering](Rendering)</small>

Configures OpenGL stencil testing state.

`public record struct StencilTestingOptions`

## Fields
|   |   |
| - | - |
| [Off](StencilTestingOptions#off) | Stencil testing disabled. |

## Properties
|   |   |
| - | - |
| [Enabled](StencilTestingOptions#enabled) | Gets whether stencil testing is enabled. |
| [StencilFunction](StencilTestingOptions#stencilfunction) | Gets the stencil comparison function. |
| [Ref](StencilTestingOptions#ref) | Gets the reference value for stencil comparison. |
| [RefMask](StencilTestingOptions#refmask) | Gets the mask applied to the reference value. |
| [Mask](StencilTestingOptions#mask) | Gets the write mask for stencil buffer updates. |

## Methods
|   |   |
| - | - |
| [Use()](StencilTestingOptions#use) | Applies stencil testing state to the GL context. |
