Proposal
========

Replace the current UCAR models (`src/ninja/ncep*`) with a generic NETCDF driver, assuming CF-1.x compliance.

Implementation Steps
--------------------

0. Write a client for motherlode/UCAR with options for models, and self-checks at runtime for var/dim changes.
0. Write a wxModelInitialization that assumes a well-formed, self-describing NETCDF forecast file, that uses CF variable names.
0. `rm -rf src/ninja/ncep*`

Freebies
--------

- Dump linking to libnetcdf directly, use gdal
- No more releases for motherlode changes, at the cost of time per download, albeit on the order of seconds.
- Pick up external NETCDF forecasts (DRI)

