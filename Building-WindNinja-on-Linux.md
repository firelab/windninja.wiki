## Install Third-Party Libraries

See `scripts/build_deps.sh` for a script to automate fetching/building/installing third party libraries.

**Install cURL, NetCDF, Qt, Boost, and GEOS:**

    sudo apt-get install libcurl4-gnutls-dev libnetcdf-dev qt4-dev-tools libboost-program-options-dev libboost-date-time-dev libgeos-dev libboost-test-dev

**Build proj:**

    wget http://download.osgeo.org/proj/proj-4.8.0.tar.gz
    tar xvfz proj-4.8.0.tar.gz
    cd proj-4.8.0 && ./configure
    make && sudo make install

**Build gdal (>= 1.9.2) with NetCDF support:**

    wget http://download.osgeo.org/gdal/gdal-1.9.2.tar.gz
    tar xvfz gdal-1.9.2.tar.gz
    cd gdal-1.9.2 && ./configure

It should have found your system installed NetCDF, GEOS, and cURL. This is indicated several lines up from the bottom of the `./configure` output as "NetCDF support: yes", etc., if not, run `./configure` again using `--with-netcdf=/path/to/netcdf/prefix`, etc.

    make && sudo make install

## Get WindNinja source

    git clone https://github.com/firelab/windninja.git 

## Start CMake

Create a build directory outside the source tree. For example, if WindNinja is in `~/src/wind/windninja`: `mkdir ~/src/wind/build`.

This build directory is where all of the build-related files will be located (executables, shared libraries, object files, qt moc files, etc.). This is done so that these files don't contaminate the source tree. One advantage of this is that all of these files can be deleted easily by just deleting the build directory.

    cd ~/src/wind/build && cmake-gui ../windninja

Select configure to start the process of setting options and identifying locations of third party libraries, etc. If asked to "Specify the generator for this project" select Unix Makefiles and choose "Use default native compilers".

The general procedure to be used in the cmake gui is to edit the "Value" fields in the Name/Value pair list appropriately, then click the configure button. This procedure must be typically done in an iterative fashion (multiple times) as one edit may add additional requirements. Read below for the possible Options available.

**CMake Options:**

The CMake build has several general options:

* CMAKE_BUILD_TYPE option can be set to debug or release
* CMAKE_INSTALL_PREFIX defines the install path
* NINJA_QTGUI flag builds the Qt interface if set. On windows, another option is available to enable the console (ENABLE_CONSOLE) which can help with debugging.
* OPENMP_SUPPORT flag enables OpenMP support, if available. OpenMP is the shared memory parallel processing method optionally used in WindNinja.
* SUPPRESS_WARNINGS flag suppresses common, known warnings that are not thought to affect the build
* VERBOSE_WARNINGS flag sets warnings to all, and supercedes SUPRESS_WARNINGS. You may also want to enable CMAKE_VERBOSE_MAKEFILE in the advanced options.

**Third party libs:**

CMake will attempt to find all of the third party libraries needed for WindNinja. All are required with the exception of Qt, if the gui is not being built. CMake has default methods for handling libraries. It will usually ask for a path to a lib, a path to an include directory, and possibly a path to a binary that can specify some configuration values for the install. Since all of the libraries are required, the CMake configuration fails when one is not found. This means you must find the paths for each lib in order, as CMake fails each time you click "Configure" on the next unfound lib. After everything is found and set, click "Generate". 

##Build WindNinja

If you have correctly configured in the cmake gui and clicked "generate", a Makefile will be built in the build directory. Next run:

    make &&  sudo make install

You may also need to run:

    sudo ldconfig

make should compile and link WindNinja to all of its dependency libraries. The WindNinja executables should be located in build/src/gui and build/src/cli for the GUI and CLI versions, respectively. The core WindNinja shared library that handles the number crunching part of WindNinja is located in build/src/ninja.

make install should install all of the necessary WindNinja binaries and other files in the location specified earlier in the cmake CMAKE_INSTALL_PREFIX option.

##Set environment variables

As of WindNinja 2.2.0, the environment variable WINDNINJA_DATA must be set. This points to datasets that windninja needs to run certain functions. If the program is built and installed, it is likely windninja can find the path, but if the build isn't 'installed' (i.e., with make install) such as when building and debugging, the environment variable need to be set:

    export WINDNINJA_DATA=~/src/wind/windninja/data

