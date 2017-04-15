Blending is the process of taking multiple heightmap source nodes and combining them into a single heightmap node. TerrainQuest supports multiple blendmodes.

## Blendmodes

Sample source images used for the blendmode examples below:

| Source A | Source B |
| ------------- | ------------- |
| ![](http://i.imgur.com/6U6ciSN.png) | ![](http://i.imgur.com/POZ4lXO.png) |

The sample images were generated using the [SquareGenerator](generators#shape-generators):

```CSharp
var sourceA = new SquareGenerator(100, 100, new Size(75,75), 0.5f);
var sourceB = new SquareGenerator(100, 100, new Size(75,75), new Point(25,25), 0.5f);
var sourceNodeA = new GeneratorNode(sourceA);
var sourceNodeB = new GeneratorNode(sourceB);
``` 

### Add
In this first examples, inserting the two source dependencies to the `BlendingNode` is shown. This will be omitted in the rest of the examples.
```CSharp
var blendNode = new BlendingNode( BlendModes.Add );
blendNode.AddDependency(sourceNodeA);
blendNode.AddDependency(sourceNodeB);
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/uYvP4TI.png) | `result = a + b` |

### Subtract

```CSharp
var blendNode = new BlendingNode( BlendModes.Subtract );
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/H3oEOum.png) | `result = a - b` |

### Multiply

```CSharp
var blendNode = new BlendingNode( BlendModes.Multiply);
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/3l5ddFo.png) | `result = a * b` |

### Screen

```CSharp
var blendNode = new BlendingNode( BlendModes.Screen);
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/LPo49sh.png) | `result = 1 - (1 - a)(1 - b)` |

### Darken

```CSharp
var blendNode = new BlendingNode( BlendModes.Darken);
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/1R6fkLr.png) | `result = min(a, b)` |

### Lighten

```CSharp
var blendNode = new BlendingNode( BlendModes.Lighten);
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/jNg95lp.png) | `result = max(a, b)` |

### Overlay

```CSharp
var blendNode = new BlendingNode( BlendModes.Overlay);
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/A3Vefds.png) | `result = a < 0.5 ? 2ab : (1 - 2(1 - a)(1 - b)` |

### Difference

```CSharp
var blendNode = new BlendingNode( BlendModes.Difference);
``` 

| Result | Blend function |
| ------------- | ------------- |
| ![](http://i.imgur.com/A3Vefds.png) | `result = a > b ? b - a : a - b´ |