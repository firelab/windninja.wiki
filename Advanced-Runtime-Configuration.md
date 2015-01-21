# Advanced Runtime Configuration

Some default values can be altered at runtime using environment variables or local configuration options.  This is a list of those values.

## General

* `NINJA_FILL_DEM_NO_DATA`: Attempt to fill no data values without checking with the user.  This *will* overwrite your input DEM.

## Point Initialization

* `NINJA_POINT_MATCH_OUT_RELAX`: Adjust the outer loop relaxation for a point initialization run.
* `NINJA_POINT_MAX_MATCH_ITERS`: Maximum outer 'loops' to try to solve a point initialization.
* `NINJA_POINT_INV_DIST_WEIGHT`: Inverse distance weighting used for point initialization, 1.0 -> inverse distance, 2.0 -> inversed distance squared, etc.

## Landfire client

* `LCP_DOWNLOAD_WAIT`: Time in seconds between attempts to contact the landfire server.
* `LCP_DOWNLOAD_TRIES`: The number of times to try downloading the lcp from landfire before quitting.  Note that `LCP_DOWNLOAD_WAIT` * `LCP_DOWNLOAD_TRIES` = total timeout for lcp.
* `LCP_KEEP_ARCHIVE`: don't delete the downloaded lcp zip archive if it's set to `ON`.

## Weather Model initialization

### NCAR THREDDS Client

* `NINJA_WX_KEEP_FORECAST`: don't delete the downloaded forecast file if it's set to `ON` (only for thredds/ncar models).
* `NINJA_DISABLE_THREDDS_UPDATE`: don't try to download thredds update file on start up if it's set to `ON`.  Note that this is completely disabled if `DISABLE_THREDDS_UPDATE` is set to `ON` in cmake.

### Nomads Client

* `NOMADS_THREAD_COUNT`: number of threads to use to download files from nomads(default: 4).  You can get good speed up from a ratio of 1:1 threads per file to 1:4.
* `NOMADS_MAX_FCST_REWIND`: number of forecast runs to go back in time to try and get a full forecast(default: 2).
* `NOMADS_VSI_BLOCK_SIZE`: If `NOMADS_USE_VSI_READ` is set to `ON` in cmake, this is the chunk size that is read in each download(default: 512).
* `NOMADS_HTTP_TIMEOUT`: The timeout in seconds for a request (default 20)
