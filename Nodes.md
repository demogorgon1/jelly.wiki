A _node_ is the basic logical network building block of _jelly_, but since no actual networking functionality is provided, you need you need to cook up your own system for letting nodes talk to each other. 

Two types of nodes are available: 

* Lock nodes: provides a table of keys, their locks, and some other metadata. Can be replicated for increased reliability, but nothing will inherently break if any of this data is lost.
* Blob nodes: this is where blobs are actually stored in a simple key-value table. These can be scaled out horizontally for increased performance and/or replication.

Code-wise these nodes are C++ class templates you instantiate. Either you can embed them directly in a game server or you can use them in dedicated processes in a larger distributed system.

Both node types function pretty much the same way and need similar housekeeping as I will describe later.

## Items
A lock node item contains a note of which game server (lock identifier) currently has exclusive access to a key (if any). It also keeps track of which blob nodes has the latest version (by sequence number) of each blob. 

A blob node item is just the blob (if resident in memory, otherwise information about where to get it from disk). It also includes the sequence number, so the game server can check it got the correct version.

Items are stored in memory in a hash-table based on blob keys.

## Write-ahead logs (WALs)
When a blob is updated on a blob node or a lock is acquired or released on a lock node, it is appended to a WAL on disk rather quickly. Completion of a request isn't signaled before it has been successfully written and flushed to a WAL. 

In order to maximize write performance, multiple WALs can exist at the same time.

When a write request is completed it might for a while only be persisted in a WAL. 

## Stores
If a WAL becomes too large or too old any items referenced by it will be flushed to disk in the form of a _store_. When a store has been succesfully written, the affected WALs can be deleted as we now know for a fact that any data in it now also exists in a store.

Stores are basically just serialized items sorted by their keys. 

A store will never be modified after it has been written and they can be seen as immutable objects. These are somewhat equivalent to _SSTables_ in Cassandra and RocksDB.

## Compaction
Since immutable stores are created once in a while because of dirty data, we need to clean up occasionally to remove some of them.
This process is called _compaction_.

Currently only one compaction strategy is supported: 

1. Sort stores into buckets based on their size.
2. If a bucket has enough stores in it, it can be compacted.

This is commonly called _Size-Tiered Compaction Strategy_ or _STCS_ and is usually recommended for write-heavy workloads.

Because stores are sorted by key and every item has a sequence number, it's very straightforward (and efficient) to perform this merge. If a key exists in both stores only the latest (by sequence number) is included in the new store.

During compaction we can also prune _tombstones_, which are created when items are deleted.

There is also an option to perform a _major compaction_, which will compact all stores in one sweep. As this can take some time, depending on how much data you have on disk, it should be seen as an offline maintenance task.

## Compression
* Lock nodes: Both WALs and stores can be compressed as single streams because no random access is required. Both are only ever loaded during database restoration.
* Blob nodes: When not all blobs fit in memory, jelly will load the latest version from whatever store file it's located in. Because of this random access, we can't treat blob node stores as single streams. Instead blobs items are compressed individually. Blob node WALs are compressed in the same way so we don't need to compress everything twice.

Currently ZSTD is the only compression algorithm available.

Compression can be disabled entirely to reduce CPU usage at the cost of increased disk usage.

## Housekeeping
_Jelly_ does not spawn any threads itself, so the application must do that if it wants to benefit from multi-threading. However, _jelly_ is designed to work in a multi-threaded environment, you just need to be careful from which threads your call particular methods of the node.

* Request-type methods (get, set, delete, etc) can be called from any thread.
* _ProcessRequests_ must be called from the "main thread", i.e. the thread that owns the node object. When called, this method batch and process all incoming requests. Write requests will be appended to WAL, but they're not going to be flushed.
* _FlushPendingWAL_ can be called from any thread. This is a blocking call that will cause the specified WAL to be flushed, after which pending requests will be signaled as completed. The idea is that this can be called from a worker thread. The interval you call this is a trade-off between latency and throughput.
* _FlushPendingStore_ must be called from main thread. It will cause all dirty items to be written to disk in a new store. Call this occasionally when you feel your WALs have grown too large.
* _CleanupWALs_ must be called from the main thread once in a while to delete WALs from disk that no longer have any references (i.e. everything in them is already in a store).
* _PerformCompaction_ can be called from any thread. It's a blocking call that will do compaction of stores on disk. You can have any number of compactions happening at the same time, as long as they don't touch the same stores.
* _PerformMajorCompaction_ can also be called from any thread, but you can only have one running at the same time.
* _ApplyCompactionResult_ should be called on the main thread when _PerformCompaction_ or _PerformMajorCompaction_ has completed.




