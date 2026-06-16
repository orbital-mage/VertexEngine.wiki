# BlendingOptions

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Rendering](Rendering)</small>

Configures OpenGL alpha blending state.

`public record struct BlendingOptions`

## Fields
|   |   |
| - | - |
| [Off](BlendingOptions#off) | Blending disabled. |
| [Basic](BlendingOptions#basic) | Standard alpha blending (`SrcAlpha`, `OneMinusSrcAlpha`). |

## Properties
|   |   |
| - | - |
| [Enabled](BlendingOptions#enabled) | Gets whether blending is enabled. |
| [SourceFactor](BlendingOptions#sourcefactor) | Gets the source blend factor. |
| [DestinationFactor](BlendingOptions#destinationfactor) | Gets the destination blend factor. |
| [AlphaSourceFactor](BlendingOptions#alphasourcefactor) | Gets the alpha source blend factor. |
| [AlphaDestinationFactor](BlendingOptions#alphadestinationfactor) | Gets the alpha destination blend factor. |

## Methods
|   |   |
| - | - |
| [Use()](BlendingOptions#use) | Applies blending state to the GL context. |
