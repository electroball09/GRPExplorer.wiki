Curve files plot curves using keyframes on a simple 2D graph.  Generally this is used for animating objects or calculating things like bullet spread or damage dropoff.

## Specification

Every curve begins with a single 4-byte version identifier, and each version is formatted differently.  As far as I know there are 3 versions:  
| ID | Description |
| --- | --- |
| 0 | Constant curve |
| 2 | Simple curve |
| 4 | Full curve |

### Version 0 - Constant Curve
This version only stores a single value after the version, which means the curve is a flat line.  The value is a single `float`.  No extra data is stored in this version of a curve.

### Version 2 - Simple curve
This version stores a variable length of X/Y pairs, without any tangents.  
| Name | Type | Description |
| --- | --- | --- |
| NumKeyframes | `short` | Number of keyframes in this curve |
| Keyframes | `SimpleKeyframe[]` | Array of the keyframes in this curve |

SimpleKeyframe:
| Name | Type | Description |
| --- | --- | --- |
| X | `float` | This keyframe's position on the X axis | 
| Y | `float` | This keyframe's position on the Y axis |

### Version 4
This version stores a fully-featured set of keyframes with X/Y position as well as incoming and outgoing tangents.  
| Name | Type | Description |
| --- | --- | --- |
| NumKeyframes | `short` | Number of keyframes in this curve |
| Flags | `byte` | Curve flags.  Needs further research but it seems that when this is set to `0F` an extra keyframe is tacked onto the end of the keyframe data |
| Keyframes | `CurveKeyframe[]` | Array of keyframe data in this curve |
| UNK_01 | `short` | After every curve of this version there is the value `0x7879`.  Needs further research |

CurveKeyframe:
| Name | Type | Description |
| --- | --- | --- |
| Flags | `byte` | A set of flags for this keyframe.  Needs further research |
| X | `float` | This keyframe's position on the X axis | 
| Y | `float` | This keyframe's position on the Y axis |
| InTangent | `float` | The incoming tangent for this keyframe |
| OutTangent | `float` | The outgoing tangent for this keyframe |