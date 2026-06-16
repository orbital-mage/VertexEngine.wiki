# Graphics3D

3D rendering types including elements, cameras, transforms, lights, and shadows.

## Elements
| Type | Description |
| ---- | ----------- |
| [[Element3D]] | Core 3D scene element with shader, transform, camera, material, textures, and lights. |
| [[SkyboxElement]] | Inward-facing cubemap skybox drawn at infinite depth. |

## Cameras
| Type | Description |
| ---- | ----------- |
| [[Camera3D]] | Abstract base for 3D cameras. |
| [[PerspectiveCamera]] | FPS-style perspective camera with euler yaw/pitch. |
| [[OrthographicCamera]] | Orthographic 3D camera with fixed world-size projection. |

## Assets
| Type | Description |
| ---- | ----------- |
| [[Transform3D]] | 3D transform with position, scale, and quaternion rotation. |
| [[Light]] | Abstract base for indexed light assets. |
| [[DirectionalLight]] | Directional light with optional shadow map. |
| [[PointLight]] | Omnidirectional point light. |
| [[SpotLight]] | Cone-shaped spot light. |
| [[Cubemap]] | Cube map texture for skyboxes and environment mapping. |

## Rendering
| Type | Description |
| ---- | ----------- |
| [[ShadowMapRenderer]] | Renders depth shadow maps for lights. |

## Quick start

```csharp
var cube = new Element3D(Shapes.Cube);

var camera = new PerspectiveCamera(Vector3.UnitZ * 3, (float)Size.X / Size.Y);
cube.Camera = camera;

Root.AddChild(cube);
```

3D elements use the built-in lit shader by default. Add [[Light]] instances to `element.Lights` to enable Phong lighting.
