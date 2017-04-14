Generators are classes that implements the `IGenerator` interface and are used to generate `HeightMap`s. Generators are usually added to the `GeneratorNode` so it can be used in the terrain generation graph structure. 

There are currently different types of generators built into TerrainQuest. These are shape generators and noise generators. More might be added later. 

## Shape generators
* **FlatGenerator** Generates a flat heightmap of a given height value
* **SquareGenerator** Generates a square in the heightmap with given dimensions, an offset and a given height value. Can also be created as a centered square where the size is determined by a ratio of the map dimensions.
* **PyramidGenerator** Generates a pyramid shape, centered in the map, with a given minimum and maximum height (from the lowest to the highest point on the pyramid) and with a size determined by a given ratio of the map dimensions.

![FlatGenerator](http://i.imgur.com/5Ju7TH8.png)
![SquareGenerator](http://i.imgur.com/9TJk0y0.png)
![PyramidGenerator](http://i.imgur.com/mqTUNot.png)

## Noise generators
* **WhiteNoiseGenerator** Generates a heightmap with white noise. 
* **SimplexNoiseGenerator** Generates a heightmap using the OpenSimplex noise generation algorithm.
* **DSNoiseGenerator** Generates a heightmap using the Diamond Square fractal algorithm. This generated map doesn't tile well, since the Diamond Square algorithm only works on square maps with dimensions that are powers of two. To overcome the size limitations, the `DSNoiseGenerator` crops the generated map to the expected dimensions, thus making tiling impossible.
* **FSBSimplexNoiseGenerator** Generates a heightmap using a Fractional Brownian Motion-like algorithm with OpenSimplex noise. It runs the OpenSimplex algorithm over multiple iterations for each point, decreasing the frequency at each iteration, thus creating a fractional noise map. The end result is comparable to Diamond Square noise without the tiling limitations. 
* **VoronoiNoiseGenerator** Generates a heightmap using Voronoi noise and squared distance to determine height. 

![WhiteNoiseGenerator](http://i.imgur.com/cZseCNv.png)
![SimplexNoiseGenerator](http://i.imgur.com/890y8vW.png)
![DSNoiseGenerator](http://i.imgur.com/MomFPve.png)
![FSBSimplexNoiseGenerator](http://i.imgur.com/buqi90J.png)
![VoronoiNoiseGenerator](http://i.imgur.com/P1mB6of.png)