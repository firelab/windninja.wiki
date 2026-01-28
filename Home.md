WindNinja
=========

Installing
------------------
We provide binaries for Windows, but require building from source for Linux and MacOS. We also support [Docker]( https://github.com/firelab/windninja/blob/master/Dockerfile).

### Binaries
* Windows users can find an installer at https://research.fs.usda.gov/firelab/products/dataandtools/windninja
* Running on Linux or MacOS requires building from source (see below)

### Compiling from source
NOTE: We are in the process of updating our dependencies to provide full support for Ubuntu 22.04, Ubuntu 24.04 and Windows 10/11. This includes modernizing our compilers, QT framework version, Windows package manager, and code. The end result will be a WindNinja with an improved GUI and better compilation support on Windows and Ubuntu - coming to the master branch Feburary 2026. 

* Linux build - Ubuntu 24.04 - coming soon
* [Linux build – Ubuntu 22.04 (limited GUI)](https://github.com/firelab/windninja/wiki/Building-WindNinja-on-Linux-22.04)
* [Windows build - Windows 10/11](https://github.com/firelab/windninja/wiki/Building-WindNinja-on-Windows-with-VCPKG)

### Docker
* [Dockerfile]( https://github.com/firelab/windninja/blob/master/Dockerfile)
* [[Building WindNinja with Docker and Using it in a HPC Environment]]

### Deprecated Build Instructions
* [Linux build – Ubuntu 20.04](https://github.com/firelab/windninja/wiki/Building-WindNinja-on-Linux-20.04)
* [Windows build for full WindNinja installer (used for Fire Lab releases and requires MSVC 2010)](https://github.com/firelab/windninja/wiki/Building-WindNinja-on-Windows-using-the-MSVC-compiler-and-gisinternals.com-dependencies)
* [Limited Windows build with vcpkg for FlamMap](https://github.com/firelab/windninja/wiki/Building-WindNinja-for-FlamMap-Farsite-on-Windows-using-VCPKG)
* [Limited Windows build with MSVC 2019 (no GUI)](https://github.com/firelab/windninja/wiki/Building-WindNinja-for-FlamMap-on-Windows-using-the-MSVC-compiler-and-gisinternals.com-dependencies)
* [Old Windows instructions (all dependencies built from source)](https://github.com/firelab/windninja/wiki/Building-WindNinja-on-Windows-using-the-MSVC-compiler)
* [Old build OpenFOAM 2.2.0 on Ubuntu 16.04 instructions](https://github.com/firelab/windninja/wiki/Building-WindNinja-on-Linux/507d3f7686933be983dbca53a299d9057fe3c166)

User Documentation
------------------

### Usage info
* [[Advanced Runtime Configuration]]
* [[Accessing third-party data]]
* [Change log](https://github.com/firelab/windninja/blob/master/NEWS.md)
* [NOMADS Weather Models](https://github.com/firelab/windninja/blob/master/doc/nomads.md)
* [[Point Sampling]]
* [[griddedInitialization]]
* [Frequently Asked Questions](https://ninjastorm.firelab.org/windninja/faq.html)

Developer Documentation
-----------------------
* [[Releasing WindNinja]]
* [[WindNinja Tests]]
* [[C API]]
* [[Coding Style ]]
* [[Synoptic API for WindNinja]]
* [[Using the BoostTest Framework]]
