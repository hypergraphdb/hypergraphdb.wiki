HyperGraphDB affords the ability to plug in various low-level storage implementations. The data model is then implemented on top of low-level storage. This page details the internals of the storage layer and what it takes to implement a replacement.

The HyperGraphDB storage layer consists of a set of interfaces that mostly provide associative arrays (key-value storage) and the ability to do lookups. Transactionality is also desirable because HGDB's concurrency model relies on snapshot isolation. 

The main, top-level interface to implement is `HGStoreImplementation`:

http://hypergraphdb.org/docs/javadoc/org/hypergraphdb/storage/HGStoreImplementation.html

The `HGStoreImplementation` is required to store raw data, `HGHandle[]` tuples and sorted _incidence sets_. Moreover, it has to provide a transaction factory so that DB operations can be conducted within the scope of a transaction. That is more or less all that is required of it. There is some wiggle room on the level of transactionality provided, depending on how HGDB itself is being used. More on that below.

And the most important related interface is the `HGIndex` which represents a key-value store:

http://hypergraphdb.org/docs/javadoc/org/hypergraphdb/HGIndex.html



