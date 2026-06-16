Welcome to the **VertexEngine** wiki!

VertexEngine is a C# graphics engine built on [OpenTK](https://opentk.net/) for 2D and 3D rendering. It uses a scene-graph model where drawable objects are organized as a tree of [[Elements]], and a [[TreeRenderer]] batches draw calls by shared assets to minimize OpenGL state changes.

## Getting started

1. Install the [NuGet package](https://www.nuget.org/packages/VertexEngine/) or reference the project directly.
2. Create a class that extends [[GameWindow]].
3. Override `OnLoad()` to build your scene and add elements to [[GameWindow#root|Root]].
4. Call `Run()` from your project's `Main()` method.

## Documentation structure

| Section | Description |
| ------- | ----------- |
| [[VertexEngine]] | Top-level entry point types |
| [[Common]] | Shared assets, elements, rendering, resources, and utilities |
| [[Graphics2D]] | 2D elements, cameras, and transforms |
| [[Graphics3D]] | 3D elements, cameras, lights, and shadows |

## Key concepts

- **[[IElement]]** — A node in the scene graph. Elements hold a [[VertexObject]], [[Shader]], and optional [[RenderOptions]].
- **[[IAsset]]** — Any object that modifies OpenGL rendering state when activated (shaders, textures, cameras, transforms, etc.).
- **[[GameWindow]]** — The application window and main game loop. Owns the scene [[Root]] and [[SimpleRenderer]].
