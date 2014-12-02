# NinjaFOAM 
This page documents the individual steps in a NinjaFOAM simulation. These steps are executed in `ninjafoam::simulate_wind()`.

1. A temporary case directory is created and the OpenFOAM files are written in `0/`, `constant/`, `system/` located in the temporary directory. The OpenFOAM files are copied from template files located in `WINDNINJA_DATA/ninjafoam.zip`. 

2. The DEM is converted to binary STL format and written to `constant/triSurface`.

3. We move into the temp directory and call `surfaceCheck constant/triSurface/<demBaseName>.stl.` This performs a check on the generated STL and writes a file called `log.json` which is later used in the `blockMeshDict` file writing.

4. We move back out of the temp directory and write `blockMeshDict`. During this step, `xmin`, `xmax`, `ymin`, `ymax`, `zmin`, `zmax`, `zmid` are read from `log.json`. This is the bounding box for `blockMesh`. Two blocks (or volumes) are created with different vertical expansion ratios, one near the terrain (smaller expansion ratio) and one farther from the terrain (larger expansion ratio). `Nx1`, `Nx2`, `Ny1`, `Ny2`, `Nz1`, `Nz2` are also written to `blockMeshDict` -- thse are the number of cells in the x/y/z direction in zone 1/2. See `ninjafoam::readLogFile()`.