# PointLight

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets.Lights](Graphics3D)</small>

An omnidirectional point light with a world-space position and optional omnidirectional shadow map.

`public class PointLight : PositionalLight`

Inheritance: [[Light]] → PositionalLight → PointLight

## Properties
Inherits position, attenuation, and shadow map properties from `PositionalLight`.

Shader uniform array name: `pointLights`.

#### Example:
```csharp
var lamp = new PointLight
{
    Position = new Vector3(0, 2, 0),
    Diffuse = Vector3.One,
    Constant = 1f,
    Linear = 0.09f,
    Quadratic = 0.032f
};

element.Lights.Add(lamp);
```
