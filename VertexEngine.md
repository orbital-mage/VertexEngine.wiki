# VertexEngine

Top-level namespace for the engine entry point.

* [[Common]] — Shared assets, elements, rendering, and utilities
* [[Graphics2D]] — 2D elements, cameras, and transforms
* [[Graphics3D]] — 3D elements, cameras, lights, and shadows
* [[IGameWindow]] — Game window interface
* [[GameWindow]] — Application window and main game loop

## NuGet package

The engine is published as [VertexEngine on NuGet](https://www.nuget.org/packages/VertexEngine/). Target framework: .NET 8.0.

## Dependencies

| Package | Purpose |
| ------- | ------- |
| OpenTK | OpenGL bindings and windowing |
| AssimpNet | 3D model importing |
| FontStashSharp | Dynamic font rendering |
| StbImageSharp | Image loading |

See [[Home]] for a getting-started guide.
