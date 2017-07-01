Effects are used to apply certain image effects, such as brightness, contrast, gamma, etc. to a height map. Effects are applied through the ImageEffectNode in the terrain graph structure. 

# Image effects

The effect samples below use the following generated base image.

| Source A | 
| ------------- | 
| ![](http://i.imgur.com/WL4ElUL.png) | 

The sample images were generated using the [DSNoiseGenerator](generators#noise-generators):

```CSharp
var source = new DSNoiseGenerator(200, 200, seed: 300);
var sourceNode = new GeneratorNode(source);
``` 

### Brightness

```CSharp
var effect = new BrightnessEffect(0.1d);
var effectNode = new ImageEffectNode(sourceNode, effect);
``` 

In this sample, 10% brightness is applied to the source image.

![](http://i.imgur.com/WL4ElUL.png)