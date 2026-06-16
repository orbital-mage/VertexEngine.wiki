# DirectionalLight

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets.Lights](Graphics3D)</small>

A directional light with a world-space direction vector and optional directional shadow map.

`public class DirectionalLight : Light`

Inheritance: [[Light]] → DirectionalLight

## Properties
|   |   |
| - | - |
| [Direction](DirectionalLight#direction) | Gets or sets the light direction vector. |
| [ShadowMap](DirectionalLight#shadowmap) | Gets or sets the [[DirectionalShadowMap]] for this light. |

Shader uniform array name: `dirLights`.

#### Example:
```csharp
var sun = new DirectionalLight
{
    Direction = Vector3.Normalize(new Vector3(-1, -1, 0)),
    Diffuse = Vector3.One,
    Ambient = new Vector3(0.1f)
};

element.Lights.Add(sun);
```
