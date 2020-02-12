This is a bare bones 64-bit build for FlamMap and avoids compiling the GUI and NinjaFoam. gisinternals.com builds GDAL and most of the dependencies needed for WindNinja. Boost is the only dependency that needs to be built from source. These instructions were tested on MSVC 2017. 

## Download GDAL from gisinternals.com

You can choose the proper architecture (x86 or amd64) and compiler version (MSVC 2008-2017).

1. Download the proper package from [here](http://gisinternals.com/sdk.php).
2. Unzip the package into a known place, such as `C:\src\x64`
3. The zip file will create a folder named `release-1911-x64`.

You might need to edit `release-1600-x64\include\boost\config\auto_link.hpp` to find the correct boost libs. For example, to link to boost built with MSVC 2010, change line 136 to:

`#define BOOST_LIB_TOOLSET "vc100"` 

Your `GIS_INTERNALS_HOME` value will point to `C:\src\x64\release-1600-x64`.

## Build boost

`cd` into `C:\src\x86\src\boost` and run

`bootstrap`

run:

`b2 install --prefix=C:/src/x64 --with-date_time --with-program_options --with-test --build-type=complete --toolset=msvc-14.1 address-model=64`

## Build WindNinja

Note: in order to generate a proper NINJA_SCM_VERSION value, git must be installed and GITCOMMAND must be set.

Download Git: https://git-scm.com/downloads

`cd` into `\build64` and run:

`cmake-gui ..\windninja`

1. Click `Configure`.
2. Choose `NMake Makefiles` as the generator.
3. Add a new entry called `BOOST_ROOT=C:/src/x64` and click `Configure` again.  This should set all the other boost paths correctly. If you still have boost errors, you may need to set `Boost_DATE_TIME_LIBRARY_RELEASE=C:/src/x64/lib`, `Boost_PROGRAM_OPTIONS_LIBRARY_RELEASE=C:/src/x64/lib`, and `Boost_UNIT_TEST_FRAMEWORK_LIBRARY_RELEASE=C:/src/x64/lib`.
4. Click `Configure`.
5. Check `USE_GIS_INTERNALS`.
6. Click `Configure`.
7. The variable `GIS_INTERNALS_HOME` will appear.  Set it to the value mentioned in the first step.
8. Click `Configure`.  There will still be errors.

9. Set the following values:
    - NINJA/NINJA_CLI = checked
    - NINJA/NINJA_QTGUI = unchecked
    - WITH/WITH_LCP_CLIENT = checked
    - WITH/WITH_NOMADS_SUPPORT = checked
    - Ungrouped Entries/ENABLE_GMTED = checked
    - Ungrouped Entries/STABILITY = checked
    - If necessary, set Ungrouped Entries/GITCOMMAND to `C:/Program Files/Git/cmd/git.exe` (default)
    - BUILD/BUILD_TESTING = unchecked
10. Click `Configure`
11. Append `/DNINJA_ENABLE_CALL_HOME` to the `CMAKE/CMAKE_CXX_FLAGS` entry.
12. Click `Configure`
13. Click `Generate`
14. Run `nmake` in the console
