# RenderOptions

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Rendering](Rendering)</small>

A mutable container for OpenGL render-state options that produces a [[RenderOptionsAsset]] snapshot when any option changes.

`public sealed class RenderOptions`

Inheritance: Object → RenderOptions

## Constructor
|   |   |
| - | - |
| RenderOptions() | Initializes render options with default OpenGL state. |

## Properties
|   |   |
| - | - |
| [Asset](RenderOptions#asset) | Gets the [[RenderOptionsAsset]] snapshot for rendering. |
| [DepthTestingOptions](RenderOptions#depthtestingoptions) | Gets or sets depth testing configuration. |
| [StencilTestingOptions](RenderOptions#stenciltestingoptions) | Gets or sets stencil testing configuration. |
| [BlendingOptions](RenderOptions#blendingoptions) | Gets or sets alpha blending configuration. |
| [FaceCullingOptions](RenderOptions#facecullingoptions) | Gets or sets face culling configuration. |

## Events
|   |   |
| - | - |
| [OptionsChanged](RenderOptions#optionschanged) | Occurs when any render option changes. |

#### Example:
```csharp
element.RenderOptions = new RenderOptions
{
    FaceCullingOptions = FaceCullingOptions.Off,
    BlendingOptions = BlendingOptions.Basic
};
```
