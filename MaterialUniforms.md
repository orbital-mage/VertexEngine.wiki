# MaterialUniforms

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Materials](Materials)</small>

Standard string constants for common material uniform and texture slot names used by the engine's built-in shaders.

`public static class MaterialUniforms`

## Fields
| Name | Description |
| ---- | ----------- |
| Ambient3 | Ambient color as a `Vector3`. |
| Diffuse3 | Diffuse color as a `Vector3`. |
| Specular3 | Specular color as a `Vector3`. |
| Reflection3 | Reflection color as a `Vector3`. |
| Refraction3 | Refraction color as a `Vector3`. |
| Diffuse4 | Diffuse color as a `Vector4`. |
| Specular4 | Specular color as a `Vector4`. |
| Reflection4 | Reflection color as a `Vector4`. |
| Refraction4 | Refraction color as a `Vector4`. |
| AmbientTexture | Ambient texture sampler. |
| DiffuseTexture | Diffuse texture sampler. |
| SpecularTexture | Specular texture sampler. |
| ReflectionTexture | Reflection texture sampler. |
| RefractionTexture | Refraction texture sampler. |
| Reflection | Reflection intensity scalar. |
| Shininess | Specular shininess scalar. |
| Refraction | Refraction intensity scalar. |
| RefractionIndex | Index of refraction scalar. |
| Environment | Environment cubemap sampler. |
| TextureScaling | UV scaling factor. |
| Color | Solid color as a `Vector3`. |
| FontAtlas | Font atlas texture for text rendering. |

#### Example:
```csharp
element.Material = { { MaterialUniforms.Color, Vector3.One } };
```
