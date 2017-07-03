Effects are used to apply certain image effects, such as brightness, contrast, gamma, etc. to a height map. Effects are applied through the ImageEffectNode in the terrain graph structure. 

# Image effects

The effect samples below use the following generated base image.

| Source | 
| ------------- | 
| ![](http://i.imgur.com/WL4ElUL.png) | 

The sample images were generated using the [DSNoiseGenerator](generators#noise-generators):

```CSharp
var source = new DSNoiseGenerator(200, 200, seed: 300);
var sourceNode = new GeneratorNode(source);
``` 

### Brightness

![](http://i.imgur.com/badSAvF.png)

In this sample, 20% (0.2d) brightness is applied to the source image. A value of zero would simply result in the source image and a negative value would reduce the brightness.

```CSharp
var effect = new BrightnessEffect(0.2d);
var effectNode = new ImageEffectNode(sourceNode, effect);
``` 

### Contrast

![](http://i.imgur.com/9UtffJi.png)

In this sample, a contrast modifier of 100 is applied to the source image. As with the brightness effect, a value of zero results in the source image and a negative value results in a low contrast height map image.

```CSharp
var effect = new ContrastEffect(100d);
var effectNode = new ImageEffectNode(sourceNode, effect);
``` 

### Gamma

![](http://i.imgur.com/tK2yBfI.png)

In this sample, a gamma modifier of 2 is applied to the source image. The gamma value must be larger than zero and a value of 1 results in the source image. 

```CSharp
var effect = new GammaEffect(2d);
var effectNode = new ImageEffectNode(sourceNode, effect);
``` 

### Intensity

![](http://i.imgur.com/OwDEbeL.png)

In this sample, 50% (0.5) intensity is applied to the source image, meaning each height value of the height map is reduced to 50%. An intensity of one would result in the source image while an intensity of zero would result in a completely black image.

```CSharp
var effect = new IntensityEffect(0.5d);
var effectNode = new ImageEffectNode(sourceNode, effect);
``` 

### Invert

![](http://i.imgur.com/jgUr9kd.png)

In this sample, the source image have been inverted.

```CSharp
var effect = new InvertEffect();
var effectNode = new ImageEffectNode(sourceNode, effect);
``` 

### Gaussian blur

![](http://i.imgur.com/2D2qIG5.png)

In this sample, the source image have been blurred using a Gaussian kernel with deviation 10 and a radius calculated from this deviation (deviation * 3 * 2 + 1 = 61 radius). Alternatively the radius can be passed in as the second constructor argument.

The algorithm uses discrete convolution in two passes, with a 1-dimensional kernel instead of the tradition 2-dimensional, to save computation. First pass blurs horizontally while second pass blurs vertically. 

```CSharp
var effect = new GaussianBlurEffect(10);
var effectNode = new ImageEffectNode(sourceNode, effect);
``` 