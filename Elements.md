# Elements

Scene graph types for organizing drawable objects in a parent/child tree.

## Core types
* [[IElement]]
* [[Element]]
* [[TreeChangedArgs]]

## Element managers
Internal managers attached to elements for propagating assets through the tree:

| Manager | Description |
| ------- | ----------- |
| ChildrenManager | Manages parent/child relationships. |
| RenderOptionsManager | Propagates [[RenderOptions]] to child elements. |
| CameraManager | Manages an element's [[Camera]]. |
| MaterialManager | Manages an element's [[Material]] and textures. |
| Transform2DManager / Transform3DManager | Manages local and global transforms. |
| Shader3DManager | Manages 3D shader sources and material bindings. |
| LightsManager | Manages an element's [[AssetSet]] of [[Light]] instances. |

## Usage

Elements form a tree rooted at [[GameWindow#root|Root]]. Each element holds a [[VertexObject]] and [[Shader]], and raises events when its assets or tree structure change. The [[TreeRenderer]] listens to these changes and rebuilds its render batches each frame.

#### Example:
```csharp
var cube = new Element3D(Shapes.Cube);
cube.Camera = new PerspectiveCamera(Vector3.UnitZ, aspectRatio);
Root.AddChild(cube);
```
