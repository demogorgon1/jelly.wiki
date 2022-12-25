A _node_ is the basic logical network building block of _jelly_. Since no actual networking functionality is provided, you need you need to cook up your own system for letting nodes talk to each other. 

Two types of nodes are available: 

* Lock nodes: provides a table of blob keys, their locks, and some other metadata.
* Blob nodes: this is where blobs are actually stored in a simple key-value table.

Code-wise they're simply C++ classes you instantiate and then they provide bunch of methods for you to call.

Both node types function pretty much the same way and need similar housekeeping as I will describe later.

## Items
A lock node item is basically a note of which game server (lock identifier) currently has exclusive access to a blob (if any). It also keeps track of which blob nodes has the latest version (by sequence number) of each blob. 

A blob node item is just the blob (if resident in memory, otherwise information about where to get it from disk). It also includes the sequence number, so the game server can check it got the correct version.

All it

## Write-ahead logs (WALs)
When a blob is updated on a blob node or a lock is acquired or released on a lock node, it is appended to a WAL on disk rather quickly. Completion of a request isn't signaled before it has been successfully written and flushed to a WAL. 

In order to maximize write performance, multiple WALs can exist at the same time. 

When a write request is completed it might for a while only be persisted in a WAL.

## Stores
Occasionally the WALs are 


