To build WindNinja on Windows, we recommend building all the third party libraries from source (described below) and **not** downloading pre-built binaries.  This will prevent issues related to incompatibilities of various runtime libraries the codes rely on (version differences and debug/release differences).  The instructions below describe how to build a release version for both 32-bit and 64-bit systems.  As such, a specific directory structure is recommended, however, all of this (debug/release, 32/64, and directory structure) could be modified.

First, build a directory structure like this:

    C:\src
        \archives -- Contains zips, tar.gz, etc. of third pary source.
        \windninja -- Contains windninja source code and binaries.
            \build32 -- Contains 32-bit windninja build
            \build64 -- Contains 64-bit windninja build
        \x64 -- Contains 64-bit third party binaries and source.
            \bin -- Contains the third party binaries (.exe, .dll).
            \data -- Contains third party data files (mostly GDAL/PROJ projection info).
            \html -- Contains some third party info (related to GDAL file formats).
            \include -- Contains the third party header files.
            \lib -- Contains the third party static and stub libraries.
            \share -- Misc. manuals and other files.
            \src -- Contains the third party extracted source.
        \x86 -- Contains 32-bit third party binaries and source.
            \bin -- Contains the third party binaries (.exe, .dll).
            \data -- Contains third party data files (mostly GDAL/PROJ projection info).
            \html -- Contains some third party info (related to GDAL file formats).
            \include -- Contains the third party header files.
            \lib -- Contains the third party static and stub libraries.
            \share -- Misc. manuals and other files.
            \src -- Contains the third party extracted source.

Download the third party library archives listed below to C:\src\archives.  Then unzip/extract them into both C:\src\x86 and C:\src\x64.

* boost 1.46.1     http://sourceforge.net/projects/boost/files/boost/1.46.1/boost_1_46_1.zip/download
* cURL 7.40.0      http://curl.haxx.se/download/curl-7.40.0.zip
* GDAL 1.11.1      http://download.osgeo.org/gdal/1.11.1/gdal1111.zip
* GEOS 3.4.2       http://download.osgeo.org/geos/geos-3.4.2.tar.bz2
* netCDF 4.3.2     ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4.3.2.zip
* PROJ 4.8.0       http://download.osgeo.org/proj/proj-4.8.0.tar.gz
* proj datumgrid data http://download.osgeo.org/proj/proj-datumgrid-1.5.zip
* Qt 4.8.5
* zlib 1.2.8