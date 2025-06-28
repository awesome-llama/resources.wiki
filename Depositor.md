The "depositor" represents the voxel that will be drawn in a similar way you can choose a color or pattern to draw in image editing/drawing software. All the shape drawing custom blocks (such as cuboids, spheres, lines, etc.) use the depositor instead of having arguments for what kind of voxel they should draw. 

The depositor consists of the following variables:
```
depositor_mode (DepositorMode)
depositor_replace (bool)
depositor_voxel (voxel)
depositor_template_index (positive int counting from 1)
depositor_template_origin (XYZ)
```
