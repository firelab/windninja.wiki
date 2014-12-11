The `terrainBlockMesher` can be used as an alternative to `snappyHexMesh`. The `terrainBlockMesher` generates a structured mesh based on the `blockMesh` utility. The z-coordinate in the mesh starts off normal to the terrain surface and gradually bends upward to the usual z-direction (normal to flat ground) at the top of the domain. In very complex terrain it may be necessary to add a flat terrain buffer surrounding the terrain of interest. The `terrainBlockMesher` works with OpenFOAM versions 2.1.1 and 2.3.0.

The default mesh utility is `snappyHexMesh`. To use `terrainBlockMesher` instead of `snappyHexMesh` use:

`mesh_type = TBM`

See here: https://github.com/jonasIWES/terrainBlockMesher