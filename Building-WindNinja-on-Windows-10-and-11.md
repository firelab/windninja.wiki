Instructions for building the WindNinja CLI and GUI on Windows 10/11.

## Make sure you have [CMake](https://cmake.org/download/), [Git](https://git-scm.com/downloads), [Visual Studio 2022](https://aka.ms/vs/17/release/vs_community.exe), and [VCPKG](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started?pivots=shell-powershell) installed before starting instructions.

## Get WindNinja Source

    git clone https://github.com/firelab/windninja.git 

## Install Third-Party Qt Library
_Note: This step can be skipped if only building the CLI._

Download the online installer [here](https://my.qt.io/download). _Note: You will need to sign in/create a Qt account._

Follow installation steps to the `Installation Options` tab. Specify the installation path, deselect `Qt 6.x.x for desktop development`, and select `Custom installation` at the bottom. 

In `Customize`, select the following options:
- Qt 6.10.2
    - Desktop
    - Sources
    - Additional Libraries
        - Qt Position
        - Qt WebChannel
- Qt WebEngine
    - Desktop
    - Sources

Once finished, continue navigation and finish the installation. 

## Install Other Third-Party Libraries and Configure CMake
_Note: The following steps should be completed in  completed in the `x64 Native Tools Command Prompt for VS 2022` command prompt._

Create a build directory outside the source tree. For example, if WindNinja is in `~/src/wind/windninja`: `mkdir ~/src/wind/build`.

This build directory is where all of the build-related files will be located (executables, shared libraries, object files, qt moc files, etc.). This is done so that these files don't contaminate the source tree. One advantage of this is that all of these files can be deleted easily by just deleting the build directory.

    cd ~/src/wind/build && cmake-gui ../windninja

Select configure to start the process of setting options and identifying locations of third party libraries, etc. If asked to "Specify the generator for this project" select `Ninja` and choose `Specify toolchain for cross-compiling`. Specify the toolchain path to your `vcpkg.cmake` and finish. For example, if VCPKG is installed at `C:/vcpkg` then the toolchain is `C:/vcpkg/scripts/buildsystems/vcpkg.cmake`. 

During configuration, CMake will automatically detect the `vcpkg.json` in the windninja directory and begin installing dependencies into `C:\path\to\build\vcpkg_installed`. 

The general procedure to be used in the cmake gui is to edit the "Value" fields in the Name/Value pair list appropriately, then click the configure button. This procedure must be typically done in an iterative fashion (multiple times) as one edit may add additional requirements. Read below for the possible Options available.

**CMake options:**

Turn on the following option:

* NINJA_CLI -- builds the WindNinja CLI

If you plan to use the optional conservation of mass and momentum solver, set:

* NINJAFOAM = ON

If you are building the GUI, set:

* NINJA_GUI = ON
* QT_DIR = C:/path/to/Qt/6.10.1/gcc_64/lib/cmake/Qt6
* Qt6_DIR = C:/path/to/Qt/6.10.1/gcc_64/lib/cmake/Qt6

The CMake build has several other general options which can be set:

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

Select Generate. In the terminal, run `ninja` in the build directory to start compilation. Once completed and if `FIRELAB_PACKAGE` was checked, run `ninja package`. This will generate the NSIS installer in the top level of the build directory. Run the installer and follow the steps to install WindNinja onto your system. 






