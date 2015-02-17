The `terrainBlockMesher` can be used as an alternative to `snappyHexMesh`. The `terrainBlockMesher` generates a structured mesh based on the `blockMesh` utility. The z-coordinate in the mesh starts off normal to the terrain surface and gradually bends upward to the usual z-direction (normal to flat ground) at the top of the domain. 

This doesn't appear to be a good meshing utility for us because it seems to require fairly flat terrain at the boundaries. Without a flat terrain buffer this tool has trouble attaching points near the boundaries. In complex terrain it is necessary to add a flat terrain buffer surrounding the terrain of interest--this is not ideal. 

Additionally, `terrainBlockMesher` works with OpenFOAM versions 2.1.1 and 2.3.0 (not 2.2.0). We can build libwindninja.so with 2.3.0, but there are some issues with how boundary conditions are applied and some changes are required for the `minZ` patchField type in `0/epsilon`. OF2.3.0 wants the `minZ` patchField set to `zeroGradient` instead of `epsilonWallFunction`.

The default mesh utility is `snappyHexMesh`. To try `terrainBlockMesher` instead of `snappyHexMesh` use:

`mesh_type = TBM`

See here: https://github.com/jonasIWES/terrainBlockMesher