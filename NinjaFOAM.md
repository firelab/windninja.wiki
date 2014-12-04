# NinjaFOAM 
This page documents the individual steps in a NinjaFOAM simulation. These steps are executed in `ninjafoam::simulate_wind()`.

1. A temporary case directory is created and the OpenFOAM files are written in `0/`, `constant/`, `system/` located in the temporary directory. The OpenFOAM files are copied from template files located in `WINDNINJA_DATA/ninjafoam.zip`. 

2. The DEM is converted to binary STL format and written to `constant/triSurface`.

3. We move into the temp directory and call `surfaceTransformPoints`. 

    `surfaceTransformPoints -translate "(0 0 <outputWindHeight>)" constant/triSurface/<demBaseName>.stl   constant/triSurface/<demBaseName>_out.stl`

    This creates an STL of the output surface. This is a surface shifted to the user-specified output wind height. It is written to `constant/triSurface/<demBaseName>_out.stl`. A log file is written to `surfaceTransformPoints.log`.

4. We call `surfaceCheck constant/triSurface/<demBaseName>.stl.` This performs a check on the generated STL and writes a file called `log.json` which is later used in the `blockMeshDict` file writing.

5. We move back out of the temp directory and write `blockMeshDict`. During this step, `xmin`, `xmax`, `ymin`, `ymax`, `zmin`, `zmax`, `zmid` are read/calculated from `log.json`. This is the bounding box for `blockMesh`. Two blocks (volumes) are created. Volume 1 is near the terrain and has a fixed vertical coordinate. The top of volume 1 (`zmid`) is the max terrain height + 1000 m. Volume 2 is above volume 1 and the vertical coordinate increases with height according to a calculated expansion ratio. The top of volume 2 (`zmax`) is the max terrain height + 3000. `Nx1`, `Nx2`, `Ny1`, `Ny2`, `Nz1`, `Nz2` are also written to `blockMeshDict` -- these are the number of cells in the x/y/z direction in zone 1/2. See `ninjafoam::readLogFile()`.

6. Write the `snappyHexMeshDict` files (`snappyHexMeshDict_cast` and `snappyHexMeshDict_layer`). `snappyHexMeshDict_cast` is written first. This file generates the castellated mesh and snaps to the surface.  