This page highlights common changes to client code that are necessary to move to the new public API.
The listing is organized by classname, along with the changes that need to be made to client usage of these classes when upgrading to the new public API. 
Please open issues or edit this page with any tips you have for changes as you encounter them.

## Reading Data

### ucar.nc2.NetcdfFile

The public static `open(*)` and `openInMemory(*)` methods from `ucar.nc2.NetcdfFile` have been moved to [ucar.nc2.NetcdfFiles](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/NetcdfFiles.html).
These use the new internal IOSP classes, which produce immutable `NetcdfFile` objects.

`NetcdfFile` objects are no longer constructed using the various `add` methods on `ucar.nc2.NetcdfFile` objects.
Instead, `NetcdfFile` objects are constructed using the a [ucar.nc2.NetcdfFile.Builder`](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/NetcdfFile.Builder.html) builder object.

### ucar.nc2.NetcdfDataset

The public static `acquireDataset(*)` and `openDataset(*)` methods from `ucar.nc2.dataset.NetcdfDataset` have been moved to [ucar.nc2.dataset.NetcdfDatasets](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/dataset/NetcdfDatasets.html).

`NetcdfDataset` objects are no longer constructed using the various `add` methods on `ucar.nc2.dataset.NetcdfDataset` objects or a `NetcdfDataset` constructor.
Instead, `NetcdfDataset` objects are constructed using the a [ucar.nc2.dataset.NetcdfFile.Builder`](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/dataset/NetcdfDataset.Builder.html) builder object.
The public static `wrap(NetcdfFile ncfile, Set<Enhance> mode)` method from `ucar.nc2.dataset.NetcdfDataset` is now `NetcdfDatasets.enhance(NetcdfFile ncfile, Set<Enhance> mode, CancelTask cancelTask)`, which should be used when enhancing a `ucar.nc2.NetcdfFile` object.

`NetcdfFile` cache related static methods are also found in `ucar.nc2.dataset.NetcdfDatasets`.

## THREDDS Client Catalogs

### thredds.catalog

Constructing and reading THREDDS Client Catalogs is now handled by [thredds.client.catalog.builder.CatalogBuilder](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/thredds/client/catalog/builder/CatalogBuilder.html)

Existing catalogs can be read using one of the following methods:

`buildFromCatref(CatalogRef catref)`
`buildFromJdom(org.jdom2.Element root, URI docBaseUri)`
`buildFromLocation(String location, URI baseURI)`
`buildFromStream(InputStream stream, URI docBaseUri)`
`buildFromString(String catalogAsString, URI docBaseUri)`
`buildFromURI(URI uri)`

## Writing with netCDF-Java

### netcdf-3 and netcdf-4 files

#### ucar.nc2.FileWriter2

Low-level writing of netcdf formatted files is now handled by [ucar.nc2.write.NetcdfFormatWriter](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/write/NetcdfFormatWriter.html), in combination with [ucar.nc2.write.NetcdfFormatWriter.Builder](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/write/NetcdfFormatWriter.Builder.html)

#### ucar.nc2.NetcdfFileWriter

Use [ucar.nc2.write.NetcdfCopier](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/write/NetcdfCopier.html) for copying a `NetcdfFile` object, or parts of one, to a netcdf-3 or netcdf-4 disk file.

#### ucar.nc2.ncml.NcMLWriter

To write to NcML (as a file, stream, or string), use (ucar.nc2.write.NcmlWriter)[https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/write/NcmlWriter.html] in combination with 

## IOSP loading

### ucar.nc2.iosp

IOSPs are now detected and loaded at runtime using Java [simple service-providers](https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html).
Custom IOSPs can be loaded into netCDF-Java by implementing the [ucar.unidata.io.spi.RandomAccessFileProvider](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/unidata/io/spi/RandomAccessFileProvider.html) interface and providing a `ucar.nc2.iosp.IOServiceProvider` provider-configuration file in the resource directory `META-INF/services` of the jar containing your IOSP.