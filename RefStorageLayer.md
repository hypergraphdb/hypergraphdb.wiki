HyperGraphDB affords the ability to plug in various low-level storage implementations. The data model is then implemented on top of low-level storage. This page details the internals of the storage layer and what it takes to implement a replacement.

The HyperGraphDB storage layer consists of a set of interfaces that mostly provide associative arrays (key-value storage) and the ability to do lookups. Transactionality is also desirable because HGDB's concurrency model relies on snapshot isolation. 

The main, top-level interface to implement is `HGStoreImplementation`:

http://hypergraphdb.org/docs/javadoc/org/hypergraphdb/storage/HGStoreImplementation.html



