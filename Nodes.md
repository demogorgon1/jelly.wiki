A _node_ is the basic logical network building block of _jelly_. Since no actual networking functionality is provided, you need you need to cook up your own system for letting nodes talk to each other. 

Two types of nodes are available: 

* Lock nodes: provides a table of blob keys, their locks, and some other metadata.
* Blob nodes: this is where blobs are actually stored in a simple key-value table.

Code-wise they're simply C++ classes you instantiate and then they provide bunch of methods for you to call.

Both node types function pretty much the same way and need similar housekeeping as I will describe later.

## Items
A lock node item is basically a note of which game server (lock identifier) currently has exclusive access to a blob (if any). It also keeps track of which blob nodes has the latest version (by sequence number) of each blob. 

A blob node item is just the blob (if resident in memory, otherwise information about where to get it from disk). It also includes the sequence number, so the game server can check it got the correct version.

Items are stored in memory in a hash-table based on blob keys.

## Write-ahead logs (WALs)
When a blob is updated on a blob node or a lock is acquired or released on a lock node, it is appended to a WAL on disk rather quickly. Completion of a request isn't signaled before it has been successfully written and flushed to a WAL. 

In order to maximize write performance, multiple WALs can exist at the same time. 

When a write request is completed it might for a while only be persisted in a WAL. 

## Stores
If a WAL becomes too large or too old any items referenced by it will be flushed to disk in the form of a _store_. When a store has been succesfully written, the affected WALs can be deleted as we now know for a fact that any data in it now also exists in a store.

Stores are basically just serialized items sorted by their keys.

A store will never be modified after it has been written and they can be seen as immutable objects. 

## Compaction
Since immutable stores are created once in a while because of dirty data, we need to clean up occasionally to remove some of them.
This process is called _compaction_ (inspired by Apache Cassandra which works in a similar way.)

Currently only one compaction strategy is supported: find the two smallest stores and merge them into a single new one.

Because stores are sorted by key and every item has a sequence number, it's very straightforward (and efficient) to perform this merge. If a key exists in both stores only the latest (by sequence number) is included in the new store.

## Lock nodes

## Blob nodes

## Housekeeping



