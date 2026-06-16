# Text

Font rendering integration via [FontStashSharp](https://github.com/FontStashSharp/FontStashSharp).

## Types
| Type | Description |
| ---- | ----------- |
| [[FontRenderer]] | Renders FontStashSharp glyph quads into a [[VertexObject]] and font atlas [[Texture2D]]. |
| [[Texture2DManager]] | FontStashSharp texture backend wrapping engine [[Texture2D]] creation. |
| [[TextElement]] | Scene element that renders dynamic text each frame. |

## Usage

Create a `FontSystem`, load a font file, and assign it to a [[TextElement]]:

```csharp
var system = new FontSystem();
system.AddFont(File.ReadAllBytes("my_font.ttf"));

var text = new TextElement
{
    Text = "Hello, World!",
    FontSystem = system,
    FontSize = 24,
    Color = Vector3.One
};

Root.AddChild(text);
```
