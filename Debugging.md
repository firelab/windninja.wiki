Set the environment variable `WRITE_FOAM_FILES` to end the run at various locations in a NinjaFOAM simulation.

`WRITE_FOAM_FILES = 0` generates the STL and writes the basic OpenFOAM case directory

`WRITE_FOAM_FILES = 1` writes the mesh dict files (but does not generate the mesh)

`WRITE_FOAM_FILES = 2` generates the mesh
