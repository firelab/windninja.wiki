Instructions for building the WindNinja CLI and GUI on Windows 10/11.

## Make sure you have [CMake](https://cmake.org/download/), [Git](https://git-scm.com/downloads), [Visual Studio 2022](https://aka.ms/vs/17/release/vs_community.exe), and [NSIS](https://nsis.sourceforge.io/Download) installed before starting instructions.

** _NOTE: All work/commands should be issued from the `x64 Native Tools Command Prompt for VS 2022` command prompt installed are with `Visual Studio 2022`._ **

## Install and build vcpkg

VCPKG is a free C/C++ package manager for acquiring and managing libraries maintained by Microsoft, see [Installing VCPKG](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started?pivots=shell-powershell).

Build vcpkg on your machine for use as a package manager.

```
git clone https://github.com/microsoft/vcpkg.git
cd C:\path\to\vcpkg
.\bootstrap-vcpkg.bat
```

Set the necessary environment variables to use vcpkg with CMake.

```
set VCPKG_ROOT=C:\path\to\vcpkg
set PATH=%VCPKG_ROOT%;%PATH%
```

## Get WindNinja Source

```
git clone https://github.com/firelab/windninja.git
```
## Installing Qt Framework
_Note: This step can be skipped if only building the CLI._

Since building the Qt binaries through vcpkg is resource heavy and time intensive, use the official Qt online installer. The online installer can be downloaded [here](https://my.qt.io/download). _Note: You will need to sign in/create a Qt account._

Follow installation steps to the `Installation Options` tab. Specify the installation path, deselect `Qt 6.x for desktop development`, and select `Custom installation` at the bottom. 

<img width="1074" height="722" alt="image" src="https://github.com/user-attachments/assets/efe0dd55-bf84-4981-aa69-af2db057e7b7" />


In `Customize`, filter by archive to view Qt 6.2.4.

<img width="1073" height="720" alt="image" src="https://github.com/user-attachments/assets/8cf687b1-d104-4539-af86-7e1b8bc3db8e" />

Then select the following options from the dropdown menu:
- Qt for Development
    - Qt
        - Qt 6.2.4
            - MSVC 2019 64-bit
            - Additional Libraries
                - Qt WebEngine
                - Qt Positioning
                - Qt Serial Port
                - Qt WebChannel

Once finished, continue until you have navigated to the `Installation Summary` page.

<img width="1071" height="720" alt="image" src="https://github.com/user-attachments/assets/72236f14-d5e2-4b68-b4bf-e4b0372fa028" />

Ensure that your summary matches the one above, then start and finish the installation. 

## Start CMake and build third-party libraries through VCPKG

Create a build directory outside the source tree. For example, if WindNinja is in `C:\src\windninja`: `mkdir C:\src\build`.

This build directory is where all of the build-related files will be located (executables, shared libraries, object files, qt moc files, etc.). This is done so that these files don't contaminate the source tree. One advantage of this is that all of these files can be deleted easily by just deleting the build directory.

`cd C:\src\build && cmake-gui ..\windninja`

If building the GUI, select `Add Entry` to add the following CMake argument:
* Name: `CMAKE_PREFIX_PATH`
* Type: `PATH`
* Value: `C:/path/to/Qt/6.2.4/msvc2019_64`

Select `Configure` to start the process of setting options and identifying locations of third party libraries, etc. When asked to "Specify the generator for this project" select `Ninja` and choose `Specify toolchain file for cross-compiling`. Specify the toolchain path to your `vcpkg.cmake` and finish. For example, if VCPKG is installed at `C:\src\vcpkg` then the toolchain is `C:\src\vcpkg\scripts\buildsystems\vcpkg.cmake`. 

During configuration, CMake will automatically detect the `vcpkg.json` in the windninja directory and begin installing dependencies into `C:\path\to\build\vcpkg_installed`. 

The general procedure to be used in the `cmake-gui` is to edit the "Value" fields in the Name/Value pair list appropriately, then click the `Configure` button. This procedure must be typically done in an iterative fashion (multiple times) as one edit may add additional requirements. Read below for the possible Options available.

**CMake options:**

Turn on the following options:

* NINJA_CLI -- builds the WindNinja CLI
* NINJA_GUI -- build the WindNinja GUI

If you plan to use the optional conservation of mass and momentum solver, set:

* NINJAFOAM = ON
* FOAM_MIN_PATH = C:\OpenFOAM-2.2.x

The CMake build has several other general options which can be set:

- CMAKE/BUILD_TYPE = release
- NINJA/NINJA_CLI = checked
- NINJA/NINJA_GUI = checked
- WITH/WITH_LCP_CLIENT = checked
- WITH/WITH_NOMADS_SUPPORT = checked
- Ungrouped Entries/ENABLE_GMTED = checked
- Ungrouped Entries/FIRELAB_PACKAGE = checked (if building installer)
- Ungrouped Entries/STABILITY = checked
- BUILD/BUILD_FETCH_DEM = checked
- BUILD/BUILD_TESTING = unchecked

Click `Generate`

If the output reads 'Generating done' you are free to exit `cmake-gui` and build WindNinja.

### Build WindNinja
From the build directory, run:

`ninja`

to start compilation. WindNinja should build without errors. Once completed, if `FIRELAB_PACKAGE` was checked, run:

`ninja package`

This will generate the NSIS installer in the top level of the build directory. Run the installer and follow the steps to install WindNinja onto your system. 






