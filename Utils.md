# Utils

General-purpose utility types for built-in shapes and resource loading.

## Types
| Type | Description |
| ---- | ----------- |
| [[Shapes]] | Prebuilt primitive [[VertexObject]] assets (square, cube, sphere). |
| [[ResourceUtils]] | Unified loader for shaders, images, scenes, and text from disk or embedded resources. |

## Resource path conventions

Paths prefixed with `~/` resolve to embedded engine resources. Paths without the prefix resolve relative to the working directory or the configured `ResourcesPath` / `ShadersPath`.

```csharp
// Embedded engine resource
var cube = Shapes.Cube;

// File on disk
var shader = Shader.FromFiles("Shaders/my_shader.frag", "Shaders/my_shader.vert");
```
