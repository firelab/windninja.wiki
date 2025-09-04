## Prerequisites
Make sure to have these installed on windows before continuing:

Cmake: https://cmake.org/download/

Git: https://git-scm.com/downloads

## Set up vcpkg and build WindNinja without GUI

Stu's instructions: https://github.com/firelab/windninja/wiki/Building-WindNinja-for-FlamMap-Farsite-on-Windows-using-VCPKG

Mason's notes: 
- Instructions assume a Unix style terminal, just change commands to work in cmd and you will be fine
- Ensure that vcpkg is a file path was no spacing. I originally had it in my user's documents directory, which caused issues when installing boost and gdal
- I would not worry about having the environment variable path being persistent

Change to the code to work (available, ):
- Any reference to cmake_minimum_required needs changed to a newer version like 3.10
- In src/ninja/kmlVector.cpp, change line `OCTDestroyCoordinateTransformation(coordTrans);` to `OCTDestroyCoordinateTransformation(
    reinterpret_cast<OGRCoordinateTransformationH>(coordTrans));`
- In src/ninja/pointInitialization.cpp, change line `OGR_DS_Destroy(poDS);` to `GDALClose(poDS);`

This will allow you to build WindNinja without the GUI

## Building windninja with GUI

Clone the vcpkg repository and run the .bat script
git clone https://github.com/microsoft/vcpkg.git
.\vcpkg\bootstrap-vcpkg.bat 

Then, clone the windninja repository

inside the repo, run
C:\vcpkg\vcpkg.exe install --triplet x64-windows
