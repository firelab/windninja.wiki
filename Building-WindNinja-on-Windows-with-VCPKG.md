## Prerequisites
Make sure these are installed before proceeding:

CMake: https://cmake.org/download/

Git: https://git-scm.com/downloads

Visual Studio 2022:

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

## Install Dependencies for Compilation

These steps should be completed in the `x64 Native Tools Command Prompt for VS 2022`. 

**Step 1**

Clone the WindNinja repo 

`git clone -b GUI-Redesign https://github.com/firelab/windninja.git`

**Step 2**

Make a build tree directory and set VCPKG's environment variable

`mkdir C:\bt`

`set VCPKG_BUILD_TREE_ROOT=C:\bt`

Note: If the environment variable is not working, try add `--x-buildtrees-root=C:\bt` to the vcpkg install command. 

Set into the repository and run VCPKG install. This will automatically use the vcpkg.json.

`cd C:\windninja`

`vcpkg install --clean-after-build`

Note: The build tree directory needs to be set to prevent errors regarding long build paths when compiling QtWebEngine. 

## Configure CMake and Compile WindNinja

**Step 1**

Create a build directory, set into it, and open the CMake GUI. 

`mkdir C:\build`

`cd C:\build`

`cmake-gui ../windninja`

Configure the project. Select `Ninja` for the generator and `Specify toolchain for cross-compiling`. Ninja was selected for fast compilation when testing the windows build. 

Specify the path to your `vcpkg.cmake` and finish. Example path: `C:/vcpkg/scripts/buildsystems/vcpkg.cmake`. 
This ensures CMake uses VCPKG as the package manager for the project. 

Cmake will automatically detect the vcpkg.json in the windninja directory. Since we have already installed the dependencies, CMake will copy the dependencies in the vcpkg_installed directory in the build directory. This is where WindNinja will detect and grab all its dependencies. 

**Step 2**

After initial configuration, we can set out build options. Recommended settings are:

- CMAKE/BUILD_TYPE = release
- NINJA/NINJA_CLI = checked
- NINJA/NINJA_QTGUI = checked
- WITH/WITH_LCP_CLIENT = checked
- WITH/WITH_NOMADS_SUPPORT = checked
- Ungrouped Entries/ENABLE_GMTED = checked
- Ungrouped Entries/FIRELAB_PACKAGE = checked (if building installer)
- Ungrouped Entries/USE_VCPKG = checked
- Ungrouped Entries/STABILITY = checked
- BUILD/BUILD_FETCH_DEM = checked
- BUILD/BUILD_TESTING = unchecked

Select Generate. Return to the terminal session in **Step 3** and run `ninja`. Once completed and if `FIRELAB_PACKAGE` was checked, run `ninja package`.






