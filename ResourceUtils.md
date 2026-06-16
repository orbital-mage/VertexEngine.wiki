# ResourceUtils

## Definition
<small>Namespace: [VertexEngine.Common.Utils](Utils)</small>

Unified loader for shaders, images, scenes, and text from disk or embedded engine resources.

`public static class ResourceUtils`

## Properties
|   |   |
| - | - |
| [ResourcesPath](ResourceUtils#resourcespath) | Gets or sets the directory for loading resource files from disk. |
| [ShadersPath](ResourceUtils#shaderspath) | Gets or sets the directory for loading shader files from disk. |

## Methods
|   |   |
| - | - |
| [GetResources(string directory)](ResourceUtils#getresourcesstring-directory) | Lists resource files in a directory. |
| [GetResourceStream(string file)](ResourceUtils#getresourcestreamstring-file) | Opens a resource as a stream. |
| [ReadTextResource(string file)](ResourceUtils#readtextresourcestring-file) | Reads a text resource. |
| [ReadImageResource(string file, ColorComponents)](ResourceUtils#readimageresourcestring-file-colorcomponents) | Loads an image as an StbImageSharp `ImageResult`. |
| [ReadSceneResource(string file, PostProcessSteps)](ResourceUtils#readsceneresourcestring-file-postprocesssteps) | Loads a 3D scene via Assimp. |
| [ReadShader(string file)](ResourceUtils#readshaderstring-file) | Reads and assembles a shader source file with `#include` resolution. |

## Path resolution

| Prefix | Resolution |
| ------ | ---------- |
| `~/file.obj` | Embedded engine resource (`VertexEngine.Resources.*`) |
| `_2D/shader.vert` | Embedded shader resource (`VertexEngine.Shaders.*`) |
| `my_file.png` | File on disk relative to `ResourcesPath` or working directory |

Used internally by [[Shader]], [[ModelImporter]], and [[Shapes]].
