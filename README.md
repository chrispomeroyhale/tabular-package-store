# TabularPackageStore (`tabular-package-store`)
This is a Swift implementation of a CoreData NSAtomicStore for loading a Tabular Data Package onto a CoreData object graph.

In practice this is useful for importing or exporting between a CoreData object graph and a [Tabular Data Package](https://github.com/frictionlessdata/datapackage-swift).

This should not be used as a backing store for CoreData because each save re-writes everything. This is because this package implements CoreData's simplier NSAtomicStore over NSIncrementalStore.

While there is not much information about how to set up NSAtomicStore this code has been working in production. This is tailor-made for one specific app and is not really intended for broad use, and it's not up to date on modern Swift conventions and expectations, but it could be used to suit another project's needs.

There's also no migration support. This package is provided as-is.

## Dependencies
The Swift implementations of DataPackage and TableSchema were originally derived from this. They were split and open sourced long ago as part of a Frictionless Data initiative.

The DialectalCSV was also purpose built initially for use in conjunction with this and TableSchema to be able to support the different "flavors" of CSV.
