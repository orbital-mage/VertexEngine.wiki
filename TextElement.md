# TextElement

## Definition
<small>Namespace: [VertexEngine.Graphics2D.Elements](Graphics2D)</small>

A dynamic text element that rasterizes string content via FontStashSharp into mesh and texture assets each update.

`public class TextElement : Element, ITextElement, ITransformElement2D, ICameraElement<TextCamera>`

Inheritance: Object → [[Element]] → TextElement

## Constructor
|   |   |
| - | - |
| TextElement() | Initializes a text element with the text shader. |

## Properties
|   |   |
| - | - |
| [Text](TextElement#text) | Gets or sets the string to render. |
| [FontSystem](TextElement#fontsystem) | Gets or sets the FontStashSharp `FontSystem`. |
| [FontSize](TextElement#fontsize) | Gets or sets the font size in points. |
| [Color](TextElement#color) | Gets or sets the text color as a `Vector3`. |
| [Material](TextElement#material) | Gets the [[Material]] containing the font atlas texture. |
| [Textures](TextElement#textures) | Gets the texture [[AssetSet]]. |
| [LocalTransform](TextElement#localtransform) | Gets or sets the local [[Transform2D]]. |
| [GlobalTransform](TextElement#globaltransform) | Gets or sets the global [[Transform2D]]. |
| [Camera](TextElement#camera) | Gets or sets the [[TextCamera]]. |

#### Example:
```csharp
var system = new FontSystem();
system.AddFont(File.ReadAllBytes("font.ttf"));

var text = new TextElement
{
    Text = "Hello!",
    FontSystem = system,
    FontSize = 16,
    Color = Vector3.One
};
```

See also: [[Text]], [[FontRenderer]]
