## Install third party libraries

See `scripts/build_deps.sh` for a script to automate fetching/building/installing third party libraries.

**Install cURL, NetCDF, Qt, Boost, and GEOS:**

    sudo apt-get install libcurl4-gnutls-dev libnetcdf-dev qt4-dev-tools libboost-program-options-dev libboost-date-time-dev libgeos-dev libboost-test-dev

**Build proj:**

1. Get proj: `wget http://download.osgeo.org/proj/proj-4.8.0.tar.gz`
2. Unpack: tar xvfz proj-4.8.0.tar.gz
3. `cd` into the proj-4.8.0 directory and run `./configure && make && sudo make install`

**Build gdal with netcdf support:**

1. Get gdal 1.9.2 (or higher): `wget http://download.osgeo.org/gdal/gdal-1.9.2.tar.gz`
2. Unpack: `tar xvfz gdal-1.9.2.tar.gz`
3. `cd` into the gdal-1.9.2 directory
4. Run `./configure`
5. It should have found your system installed netcdf, geos, and cURL. This is indicated several lines up from the bottom of the `./configure` output as "NetCDF support: yes", etc., if not, run `./configure` again using `--with-netcdf=/path/to/netcdf/prefix`, etc.
6. Run `make && sudo make install`

## Get WindNinja source

**Checkout the WindNinja source code with git:**

    git clone https://github.com/firelab/windninja.git 

## Start CMake

Create a build directory outside the source tree. For example, if windninja is in `/home/natalie/src/wind/windninja` create a folder outside of windninja: `mkdir /home/natalie/src/wind/build`.

This build directory is where all of the build related files will be located (executables, shared libraries/dlls, object files, qt moc files, etc.). This is done so that these files don't contaminate the source tree. One advantage of this is that all of these files can be deleted easily by just deleting everything in the build directory.

`cd` into the build directory and run: `cmake-gui ../windninja` or `cmake-gui /home/natalie/src/wind/windninja` (if you installed windninja in `/home/natalie/src/wind/windninja`) which starts cmake from the build directory but tells it that your source code is located in the `/home/natalie/src/wind/windninja` directory. The cmake gui should open. 

Alternatively, you can run: `ccmake ../windninja`. To generate CodeBlocks project files when running ccmake, use: `ccmake ../windninja -G "CodeBlocks - Unix Makefiles"`.

The following steps are similar whether cmake-gui or ccmake is used.

Click the configure button to start the process of setting options and identifying locations of third party libraries, etc. If asked to "Specify the generator for this project" select Unix Makefiles and choose "Use default native compilers".

The general procedure to be used in the cmake gui is to edit the "Value" fields in the Name/Value pair list appropriately, then click the configure button. This procedure must be typically done in an iterative fashion (multiple times) as one edit may add additional requirements. Read below for the possible Options available.

**CMake Options:**

The CMake build has several general options:

* CMAKE_BUILD_TYPE option can be set to debug or release
* CMAKE_INSTALL_PREFIX defines the install path
* NINJA_QTGUI flag builds the Qt interface if set. On windows, another option is available to enable the console(ENABLE_CONSOLE) which can help with debugging.
* OPENMP_SUPPORT flag enables OpenMP support, if available. OpenMP is the shared memory parallel processing method optionally used in WindNinja.
* SUPPRESS_WARNINGS flag suppresses common, known warnings that are not thought to affect the build
* VERBOSE_WARNINGS flag sets warnings to all, and supercedes SUPRESS_WARNINGS. You may also want to enable CMAKE_VERBOSE_MAKEFILE in the advanced options.

**Third party libs:**

CMake will attempt to find all of the third party libraries needed for WindNinja. All are required with the exception of Qt, if the gui is not being built. Otherwise all are required. CMake has default methods for handling libraries. It will usually ask for a path to a lib, a path to an include directory, and possibly a path to a binary that can specify some configuration values for the install. Since all of the libraries are required, the CMake configuration fails when one is not found. This means you must find the paths for each lib in order, as CMake fails each time you click "Configure" on the next unfound lib. After everything is found and set, click "Generate". 

##Build WindNinja

If you have correctly configured in the cmake gui and clicked "generate", a Makefile will be built in the build directory.

Run `make` and `sudo make install`.

You may also need to do `sudo ldconfig`.

make should compile and link WindNinja to all of its dependency libraries. The WindNinja executables should be located in build/src/gui and build/src/cli for the gui and command line (cli) versions, respectively. The core WindNinja shared library that handles the number crunching part of WindNinja is located in build/src/ninja.

make install should install all of the necessary WindNinja binaries and other files in the location specified earlier in the cmake CMAKE_INSTALL_PREFIX option.

##Set environment variables

As of WindNinja 2.2.0, the environment variable WINDNINJA_DATA must be set. This points to datasets that windninja needs to run certain functions. If the program is built and installed, it is likely windninja can find the path, but if the build isn't 'installed' (ie make install) such as when building and debugging, the environment variable may not have to be set.

    export WINDNINJA_DATA=/home/kyle/src/windninja/trunk/data

