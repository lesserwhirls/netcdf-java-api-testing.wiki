## Overview

Thank you for being a part of the netCDF-Java Public API Testing group!
The focus here is on discussions through the use of repository issues, and guidelines/documentation on the repository wiki.
The intention is to archive this repository under the Unidata GitHub organization once the public API is complete, and thus is "short lived".
Much of the wiki content will likely end up in the netCDF-Java documentation in some form.

The netCDF-Java javadocs will serve as living document describing the public API.
As you test moving to the new API, please let us know of holes you encounter in the javadoc descriptions.
For more information, please visit the [Javadocs page](https://github.com/lesserwhirls/netcdf-java-api-testing/wiki/Javadocs).

The [Client Changes page](https://github.com/lesserwhirls/netcdf-java-api-testing/wiki/Client-changes) lists common changes to client code that are necessary to move to the new public API.

Note that not all IOSPs are available for use in the new API, which means some file formats may be unreadable at this point.
Please see the [IOSP page](https://github.com/lesserwhirls/netcdf-java-api-testing/wiki/IOSPs) for more details.

As with IOSPs, not all Conventions are available for use in the new API.
Please see the [Conventions page](https://github.com/lesserwhirls/netcdf-java-api-testing/wiki/Conventions) for more details.

Currently, the Scientific Feature Types (`ucar.nc2.dt`, `ucar.nc2.ft`, `ucar.nc2.ft2`) are deprecated without replacement.
These need to be extensively refactored, and will be addressed by a future effort.

## Suggested testing/feedback workflow

The general approach is to try to build your code against netCDF-Java 5.4 snapshots and see what deprecation warnings appear.
Using the [Client Changes page](https://github.com/lesserwhirls/netcdf-java-api-testing/wiki/Client-changes) as a guide, and the [Javadocs page](https://github.com/lesserwhirls/netcdf-java-api-testing/wiki/Javadocs) to fill in the gaps, see if you can reduce the number of deprecation warning messages to zero.
If there is functionality missing from the new API, or you are having a hard time finding a path forward, please open an [issue in this repository](https://github.com/lesserwhirls/netcdf-java-api-testing/issues).
Note that you might encounter bugs that were not present (or maybe not as "in your face") in previous versions.
For these cases, go ahead an open an issue in this repository as well.
We can transfer the issue over to the main repository if needed, but keeping all new API feedback in one place will help helpful for now.