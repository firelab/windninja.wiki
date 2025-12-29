## Prerequisites
Make sure these are installed before proceeding:

Cmake: https://cmake.org/download/

Git: https://git-scm.com/downloads

## Install and build vcpkg
VCPKG is a free C/C++ package manager for acquiring and managing libraries maintained by Microsoft.

See [Installing vcpkg](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started?pivots=shell-powershell) 

In short, you will need to clone the vcpkg repository, and run the bootstrap script. You only need to follow Step 1 and the first part of Step 2

**Step 1**

`git clone https://github.com/microsoft/vcpkg.git`

`cd vcpkg`

`.\bootstrap-vcpkg.bat`

The above will build vcpkg on your machine for use as a package manager

**Step 2**

Set the necessary environment variables

You can set the necessary environment variables for a single terminal session or permanently.

**Single Session**

`$env:VCPKG_ROOT = "C:\path\to\vcpkg"
$env:PATH = "$env:VCPKG_ROOT;$env:PATH"`

**Permanently**

Open Windows System Environment Variables dialog, and select 'New'. Enter VCPKG_ROOT as the variable name and the complete path to the root of the vcpkg repo on your machine as the variable value.

The PATH variable also needs to be modified so that vcpkg can be run from within a shell. Open the Windows System Environment Variables dialog, and scroll through the variables and find 'Path', and select Edit. In the Edit dialog select New, and enter the complete path to the vcpkg directory. Note: This should be the same path as you set for VCPKG_ROOT. 

Select OK to close the dialogs.

vcpkg is now set up for use on your machine.

## Install Dependencies and Configure Project
**Step 1**

Clone the WindNinja repo 

`git clone -b GUI-Redesign https://github.com/firelab/windninja.git`

**Step 2**
Note: 
Make a build folder

`mkdir build`

`cd build`



`cmake-gui ../path/to/windninja`

**Step 3**

Configure the project. Select `Ninja` for the generator and `Specify toolchain for cross-compiling`

Specify the path to your `vcpkg.cmake`. Ex: `C:/vcpkg/scripts/buildsystems/vcpkg.cmake` and select finish. 

Cmake will automatically detect the vcpkg.json in the windninja directory and begin to install the necessary dependencies. Since VCPKG builds dependencies from source, the configuration will take time and storage space. 

**Step 4**








