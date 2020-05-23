This page highlights common changes to client code that are necessary to move to the new public API.

As a rule, deprecated methods indicate their replacement in the Javadoc. Consider the javadoc definitive and open an issue if it is incorrect, misleading, or missing. In some cases, functionality is being withdrawn. If that impacts you and there is no workaround please let us know.

Please open issues or edit this page with any tips you have for changes as you encounter them.

## Design considerations

### Best practices for Java Libraries

We are following [Google Best Practices for Java Libraries](https://jlbp.dev/) for the evolution of interconnected Java libraries. If you are building Java libraries for use by others outside of your organization, we strongly recommend them.

Our transition to using these practices is a long term goal that will be realized over the next several versions of Netcdf-Java.

### Building Immutable Objects

The overarching change being made for version 6 is to make (almost) all objects immutable. To do so, methods that mutate internal state are deprecated in version 5, and will be removed in version 6. Creating an object is done with a [Builder](https://en.wikipedia.org/wiki/Builder_pattern), which are static nested classes within the class that is being built. All builders follow the same [fluent api](https://en.wikipedia.org/wiki/Fluent_interface) idiom: `Class.builder().setProperty(*).addProperty(*).build()`.

Separating the creation and the use of an object greatly simplifies the API, and immutability has proven to be an essential tool for bug-free programming.

### Changing Collection return types to Immutable

Most methods that return a Collection will return the Immutable variant of it in version 6. For example, List<*> will become ImmutableList<*>, Set<*> will become ImmutableSet<*>, Map<*> will become ImmutableMap<*>, etc.

We will use the [Guava](https://guava.dev/) immutable collections in order to make immutability part of the API contract.

Since ImmutableList implements List, client code does not need to be changed to compile. 

See https://github.com/google/guava/wiki/ImmutableCollectionsExplained for more background.

## ucar.nc2

### ucar.nc2.Attribute

An Attribute no longer has a reference to its containing Group or Variable. 

There is no getFullName(); getName() is preferred, getShortName() returns getName().

### ucar.nc2.CDMNode

CDMNode will be moved into the DAP modules that use it. The classes in ucar.nc2 will not extend it.

### ucar.nc2.Dimension

A Dimension no longer has a reference to its containing Group.

There is no getFullName(); getName() is preferred, getShortName() returns getName().

Public static methods from `ucar.nc2.Dimension` have been moved to [ucar.nc2.Dimensions](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/Dimensions.html).

### ucar.nc2.EnumTypedef

The method getMap() return a BiMap. Since a Bimap is a Map, client code does not need to change.

String lookupEnumString(int e) returns null if not found.

### ucar.nc2.Group 

Group does not implement AttributeContainer in 6, use Group.attributes(). findAttribute(String name) and findAttributeString(String attName, String defaultValue) remain as convenience methods that call the equivalent method in attributes().

Use findGroupLocal() instead of findGroup() to look for subgroups local to this Group. 

Use findVariableLocal() instead of findVariable() to look for variables local to this Group. Use findVariableOrInPsrent() to look for variables in this Group or a parent Group. Use NetcdfFile.findVariable(String fullNameEscaped) to find a variable anywhere in the NetcdfFile using the full name.

### ucar.nc2.NetcdfFile

All public static methods from `ucar.nc2.NetcdfFile` have been moved to [ucar.nc2.NetcdfFiles](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/NetcdfFiles.html).
NetcdfFiles uses the new internal IOSP classes, which produce immutable `NetcdfFile` objects.

In particular, `open(*)` and `openInMemory(*)` have been moved to NetcdfFiles.

As described above, `NetcdfFile` objects are no longer constructed using a constructor with various mutator methods, such as the `add` methods on `ucar.nc2.NetcdfFile` objects.
Instead, `NetcdfFile` objects are constructed using a [ucar.nc2.NetcdfFile.Builder`](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/NetcdfFile.Builder.html) builder object.

### ucar.nc2.Variable

Variable does not implement AttributeContainer in 6, use Variable.attributes(). findAttribute(String name) and findAttributeString(String attName, String defaultValue) remain as convenience methods that call the equivalent method in attributes().

## ucar.nc2.dataset


### ucar.nc2.NetcdfDataset

All public static methods from `ucar.nc2.dataset.NetcdfDataset` have been moved to [ucar.nc2.dataset.NetcdfDatasets](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/dataset/NetcdfDatasets.html).

In particular the `acquireFile(*)`, `acquireDataset(*)`, `openFile(*)` and `openDataset(*)` methods have been moved to NetcdfDatasets.

`NetcdfDataset` objects are no longer constructed using a constructor and the various mutator methods such as `add` methods on `ucar.nc2.dataset.NetcdfDataset`.
Instead, `NetcdfDataset` objects are constructed using the a [ucar.nc2.dataset.NetcdfFile.Builder`](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/dataset/NetcdfDataset.Builder.html) builder object.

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

To write to NcML (as a file, stream, or string), use [ucar.nc2.write.NcmlWriter](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/nc2/write/NcmlWriter.html) in combination with 

## IOSP loading

### ucar.nc2.iosp

IOSPs are now detected and loaded at runtime using Java [simple service-providers](https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html).
Custom IOSPs can be loaded into netCDF-Java by implementing the [ucar.unidata.io.spi.RandomAccessFileProvider](https://docs.unidata.ucar.edu/netcdf-java/5.4/javadoc/ucar/unidata/io/spi/RandomAccessFileProvider.html) interface and providing a `ucar.nc2.iosp.IOServiceProvider` provider-configuration file in the resource directory `META-INF/services` of the jar containing your IOSP.