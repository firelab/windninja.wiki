## Overview
Transport of a passive scalar `T` is done with `scalarTransportFoam`. This solver is used to obtain a solution to the advection-diffusion equation given a known velocity field `U`. 

    dT           
    -- + Div(UT) - Laplacian(RT) = 0
    dt           

The diffusion coefficient `R` is assumed to be a constant scalar.

## Steps
See [here](http://web.student.chalmers.se/groups/ofw5/Advanced_Training/SwirlTestWithGit.pdf) for an example. The following steps assume the velocity field `U` is already defined on a mesh. A custom utility called `myScalarTransportFoam` is compiled in `$FOAM_USER_APPBIN` (or `$FOAM_APPBIN`) based on `$FOAM_SOLVERS/basic/scalarTransportFoam`. The source code is in `windninja/src/ninjafoam/utility/myScalarTransportFoam` and includes `createFields.H` and `myScalarTransportFoam.C`.

* The scalar field `T` and the vector field `U` are read in and the diffusion coefficient is defined in `createFields.H`.
* The diffusion coefficient is read from `constant/transportProperties`.
* The source term can be defined in `0/source` or in `myScalarTransportFoam` (the current setup).
```
dimensionedScalar source
(  
    "source", dimensionSet(0, 0, -1, 1, 0), 1.0  
);
```
* The boundary conditions are specified in `0/T`.
* A template `controlDict` for `scalarTransportFoam` is included in `windninja/data/ninjafoam.zip`. 

## Limitations
Assuming a single constant diffusion coefficient is a limitation. A better approach would be to allow different diffusivities in the horizontal and vertical directions and based on atmospheric stability.

    dT/dt + Div(UT) - d/dx(Rx(dC/dx)) - d/dy(Ry(dC/dy)) - d/dz(Rz(dC/dz)) = 0

where `Rx`, `Ry`, and `Rz` are the eddy diffusivities. As a first attempt we could calculate the eddy diffusivities based on mixing length theory as:

    Rz = lm * dU/dz 
    lm = 0.4 * z where z is distance to the wall
    Rx = Ry = 2*Rz

Stability parameterizations (e.g., Kumar and Sharan 2012) could also be used.

