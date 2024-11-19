# Building WindNinja for FlamMap/Farsite on Windows using VCPKG
These are instructions for building WindNinjadll.dll for Windows for use with FlamMap and Farsite families of models in the FireModels repository.

VCPKG is a free C/C++ package manager for acquiring and managing libraries maintained by Microsoft.

## Install and build vcpkg
See [Installing vcpkg](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started?pivots=shell-powershell) 

In short, you will need to clone the vcpkg repository, and run the bootstrap script. You only need to follow Step 1 and the first part of Step 2

Step 1
`git clone https://github.com/microsoft/vcpkg.git`

`cd vcpkg`

`.\bootstrap-vcpkg.bat`

The above will build vcpkg on your machine for use as a package manager

Step 2

