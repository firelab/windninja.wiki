## Prerequisites
Make sure these are installed before proceeding:

CMake: https://cmake.org/download/

Git: https://git-scm.com/downloads

Visual Studio 2022:

These next steps should be completed in the `x64 Native Tools Command Prompt for VS 2022`. 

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

## Install QT Dependencies

**Step 1**

Download the online installer [here](https://my.qt.io/download). You will need to create a QT Account. 

**Step 2**

Navigate through Welcome, Login, and Open Source Obligations panels. Once at installation options, select custom installation at the bottom. Note the path specified for the QT installation. 

Options to select:
- Qt 6.9.3
- Qt WebEngine for Qt 6.9.3
- If storage is an issue, expand these options and deselect binaries for systems not needed, like MSVC 2022 ARM64, Android, etc. 

Once finished, continue navigation and start the installation. 

## Install Dependencies and Configure CMake

**Step 1**

Clone the WindNinja repo 

`git clone -b GUI-Redesign-windows-refinement https://github.com/firelab/windninja.git`

**Step 2**

Create a build directory, navigate to it, and open CMake.

`mkdir C:\build`

`cd C:\build`

`cmake-gui ../windninja`

Configure the project. Select `Ninja` for the generator and `Specify toolchain for cross-compiling`. Ninja was selected for fast compilation when testing the windows build. 

Specify the path to your `vcpkg.cmake` and finish. Example path: `C:/vcpkg/scripts/buildsystems/vcpkg.cmake`. 
This ensures CMake uses VCPKG as the package manager for the project. 

CMake will automatically detect the vcpkg.json in the windninja directory. It will begin installing the dependencies into `C:\path\to\build\vcpkg_installed`. 

**Step 3**

Since QT was not installed via VCPKG, a configuration error will occur asking for the QT_DIR environment variable. Set this to `C:\path\to\QT\6.9.3\msvc2022_64\lib\cmake\Qt6`. Do this again for the Qt6_DIR environment variable. 

**Step 4**

Now we are able to specify build options and generate. Recommended settings are:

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

Select Generate. In the terminal, run ninja in the build directory to start compilation. Once completed and if `FIRELAB_PACKAGE` was checked, run `ninja package`. This will generate the NSIS installer in the top level of the build directory. Run the installer and follow the steps to install WindNinja onto your system. 






