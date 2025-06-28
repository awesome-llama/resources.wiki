The canvas is the 3D cuboid environment of voxels. Its dimensions are given with three variables containing positive integers only: 

* `canvas_size_x`
* `canvas_size_y`
* `canvas_size_z`

All voxels are stored in a goboscript struct list named `canvas`. These compile to Scratch lists for each voxel attribute: `r`, `g`, `b`, `opacity`, `emission`.

Voxels are indexed from 0. A canvas with size x of 4 would have voxels located at 0,1,2,3.

The canvas and 3D world uses a [right-handed east-counter-clockwise coordinate system](https://awesome-llama.github.io/articles/coordinate-system-conventions). Angles are measured in degrees.