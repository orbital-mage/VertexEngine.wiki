# ShadowMapRenderer

## Definition
<small>Namespace: [VertexEngine.Graphics3D.Rendering](Graphics3D)</small>

A specialized [[TreeRenderer]] that renders depth-only shadow maps for lights with shadow support.

`public class ShadowMapRenderer : TreeRenderer`

Inheritance: [[TreeRenderer]] → ShadowMapRenderer

## Constructor
|   |   |
| - | - |
| ShadowMapRenderer(IElement root) | Creates a shadow map renderer for the given scene root. |

## Properties
|   |   |
| - | - |
| [Lights](ShadowMapRenderer#lights) | Gets the set of [[Light]] instances to render shadow maps for. |

## Methods
|   |   |
| - | - |
| [Draw()](ShadowMapRenderer#draw) | Renders shadow depth maps grouped by shadow shader, binding each light's shadow FBO. |

Only lights with a non-null `ShadowMap` are rendered. See [[Graphics3D]] for light and shadow map types.
