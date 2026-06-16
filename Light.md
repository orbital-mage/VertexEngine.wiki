# Light

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Assets.Lights](Graphics3D)</small>

Abstract base class for indexed light assets that supply ambient, diffuse, and specular uniforms to 3D shaders.

`public abstract class Light : IIndexedAsset`

Implements: [[IIndexedAsset]]

Derived by: [[DirectionalLight]], [[PointLight]], [[SpotLight]]

## Properties
|   |   |
| - | - |
| [Grouping](Light#grouping) | Gets the light type group name used for shader uniform array indexing. |
| [Ambient](Light#ambient) | Gets or sets the ambient color as a `Vector3`. |
| [Diffuse](Light#diffuse) | Gets or sets the diffuse color as a `Vector3`. |
| [Specular](Light#specular) | Gets or sets the specular color as a `Vector3`. |
| [ShadowMap](Light#shadowmap) | Gets the optional shadow map for this light. |

## Methods
|   |   |
| - | - |
| [Use(Dictionary&lt;Type, IAsset&gt; assets, int unit)](Light#usedictionarytype-iasset-assets-int-unit) | Sets light uniforms at the given array index. |

Add lights to an [[Element3D]] via `element.Lights.Add(light)`. The 3D shader uses preprocessor definitions to enable the appropriate number of each light type.

See also: [[ShadowMapRenderer]]
