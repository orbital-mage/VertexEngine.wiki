# MaterialChangeArgs

## Definition
<small>Namespace: [VertexEngine.Common.Assets.Materials](Materials)</small>

Event payload describing the kind of change that occurred to a [[Material]].

`public class MaterialChangeArgs : EventArgs`

Inheritance: EventArgs → MaterialChangeArgs

## Fields
|   |   |
| - | - |
| [Default](MaterialChangeArgs#default) | No significant change flags set. |
| [FootPrintChanged](MaterialChangeArgs#footprintchanged) | A uniform's type changed, requiring shader recompilation. |
| [TexturesUpdated](MaterialChangeArgs#texturesupdated) | A texture binding was added or changed. |
| [FullChange](MaterialChangeArgs#fullchange) | Both footprint and texture flags are set. |

## Properties
|   |   |
| - | - |
| [IsFootPrintChanged](MaterialChangeArgs#isfootprintchanged) | Gets whether a uniform type changed. |
| [AreTexturesUpdated](MaterialChangeArgs#aretexturesupdated) | Gets whether any texture bindings changed. |

## Methods
|   |   |
| - | - |
| [Get(bool isFootPrintChanged, bool areTexturesUpdated)](MaterialChangeArgs#getbool-isfootprintchanged-bool-aretexturesupdated) | Creates a change args instance with the specified flags. |

### Get(bool isFootPrintChanged, bool areTexturesUpdated)
Creates a [[MaterialChangeArgs]] instance with the specified change flags.

`static MaterialChangeArgs Get(bool isFootPrintChanged, bool areTexturesUpdated)`
