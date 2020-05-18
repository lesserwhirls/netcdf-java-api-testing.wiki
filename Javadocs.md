NetCDF-Java began its life around Java version 0.8, that is, before Java itself had a stable release in 1996.
Over the years the priority was to deliver functionality, and the API has developed without a clear delineation between public API and private implementation.
Because of the current unclear landscape, getting the API "right" in terms of base functionality that users have grown to expect is going to be pretty difficult, but is very much needed if we want netCDF-Java to be useful for another generation.
It will rely heavily on your feedback, so thank you for joining the effort!

Currently, the [netCDF-Java 5.4 javadocs](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/index.html?overview-summary.html) provides a first pass view of the public API, although it does not always provide the necessary details as it's a work in progress.
As changes are made to the master branch on the Unidata/netcdf-java repository, the documentation is regenerated and updated within 10 minutes or so of the commit.
As such, the javadocs will serve as living document describing the public API.
As you test moving to the new API, please let us know of holes you encounter in the javadoc descriptions.
