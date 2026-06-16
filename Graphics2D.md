# Graphics2D

2D rendering types including elements, cameras, and transforms.

## Elements
| Type | Description |
| ---- | ----------- |
| [[Element2D]] | General-purpose 2D scene element with material, transform, and camera. |
| [[TextElement]] | Dynamic text rendered via FontStashSharp. |
| [[TextureElement]] | Screen-space textured quad sized to its [[Texture2D]]. |

## Assets
| Type | Description |
| ---- | ----------- |
| [[Camera2D]] | 2D camera with pan, zoom, and rotation. |
| [[TextCamera]] | Pixel-aligned orthographic camera for HUD/text (origin at top-left). |
| [[Transform2D]] | Viewport-aware 2D transform with translation, scale, rotation, and screen coordinates. |

## Quick start

```csharp
var square = new Element2D(Shapes.Square)
{
    Material = { { MaterialUniforms.Color, Vector3.UnitX } },
    GlobalTransform = { Size = new Vector2i(200, 200) }
};

Root.AddChild(square);
```

2D elements default to the built-in color shader and disable face culling. A [[Camera2D]] is created automatically on each [[Element2D]].
