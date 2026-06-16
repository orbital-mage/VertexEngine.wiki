# SpotLight

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets.Lights](Graphics3D)</small>

A cone-shaped spot light with position, direction, cutoff angle, and attenuation.

`public class SpotLight : PositionalLight`

Inheritance: [[Light]] → PositionalLight → SpotLight

## Properties
|   |   |
| - | - |
| [Direction](SpotLight#direction) | Gets or sets the spot light direction vector. |
| [CutOff](SpotLight#cutoff) | Gets or sets the inner cutoff angle in degrees. |
| [OuterCutOff](SpotLight#outercutoff) | Gets or sets the outer cutoff angle in degrees. |

Also inherits position and attenuation from `PositionalLight`.

Shader uniform array name: `spotLights`.
