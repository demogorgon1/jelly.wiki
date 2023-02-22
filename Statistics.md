## Overview

You can use the [jelly::IStats](https://demogorgon1.github.io/jelly/classjelly_1_1IStats.html) interface (acquired through [jelly::IHost](https://demogorgon1.github.io/jelly/classjelly_1_1IHost.html)) to query internal database runtime statistics:

    jelly::IStats::Counter counter = host.GetStats()->GetCounter(jelly::IStats::ID_DISK_WRITE_BLOB_WAL_BYTES);
    printf("Blob node WAL disk writes: %zu MB/s\n", counter.m_rate / (1024 * 1024));

Type|Description
:-|:-
Counter|An increasing value, its rate of change, and the moving average filtered rate. Useful for data transfer rates. See [jelly::IStats::Counter](https://demogorgon1.github.io/jelly/structjelly_1_1IStats_1_1Counter.html).
Sampler|Samples a number and keeps track of minimum, maximum, average, and histogram. Mostly used for time measurements. See [jelly::IStats::Sampler](https://demogorgon1.github.io/jelly/structjelly_1_1IStats_1_1Sampler.html).
Gauge|Measures the level of some number, for example disk space or memory used. See [jelly::IStats::Gauge](https://demogorgon1.github.io/jelly/structjelly_1_1IStats_1_1Gauge.html).

## Statistics

Id|String Id|Type
:-|:-|:-
ID_APPLY_BLOB_COMPACTION_TIME|apply_blob_compaction_time|Sampler
ID_APPLY_LOCK_COMPACTION_TIME|apply_lock_compaction_time|Sampler
ID_AVAILABLE_DISK_SPACE|available_disk_space|Gauge
ID_BLOB_DELETE_TIME|blob_delete_time|Sampler
ID_BLOB_GET_TIME|blob_get_time|Sampler
ID_BLOB_SET_TIME|blob_set_time|Sampler
ID_BLOB_WAL_COUNT|blob_wal_count|Gauge
ID_CLEANUP_BLOB_WALS_TIME|cleanup_blob_wals_time|Sampler
ID_CLEANUP_LOCK_WALS_TIME|cleanup_lock_wals_time|Sampler
ID_COMPRESSED_BLOB_SIZE|compressed_blob_size|Sampler
ID_DISK_READ_BLOB_STORE_BYTES|disk_read_blob_store_bytes|Counter
ID_DISK_READ_BLOB_WAL_BYTES|disk_read_blob_wal_bytes|Counter
ID_DISK_READ_LOCK_STORE_BYTES|disk_read_lock_store_bytes|Counter
ID_DISK_READ_LOCK_WAL_BYTES|disk_read_lock_wal_bytes|Counter
ID_DISK_WRITE_BLOB_STORE_BYTES|disk_write_blob_store_bytes|Counter
ID_DISK_WRITE_BLOB_WAL_BYTES|disk_write_blob_wal_bytes|Counter
ID_DISK_WRITE_LOCK_STORE_BYTES|disk_write_lock_store_bytes|Counter
ID_DISK_WRITE_LOCK_WAL_BYTES|disk_write_lock_wal_bytes|Counter
ID_FLUSH_PENDING_BLOB_STORE_TIME|flush_pending_blob_store_time|Sampler
ID_FLUSH_PENDING_BLOB_WAL_TIME|flush_pending_blob_wal_time|Sampler
ID_FLUSH_PENDING_LOCK_STORE_TIME|flush_pending_lock_store_time|Sampler
ID_FLUSH_PENDING_LOCK_WAL_TIME|flush_pending_lock_wal_time|Sampler
ID_LOCK_DELETE_TIME|lock_delete_time|Sampler
ID_LOCK_TIME|lock_time|Sampler
ID_LOCK_WAL_COUNT|lock_wal_count|Gauge
ID_MEMORY_USAGE|memory_usage|Gauge
ID_OBEY_RESIDENT_BLOB_LIMITS_TIME|obey_resident_blob_limits_time|Sampler
ID_PERFORM_BLOB_COMPACTION_TIME|perform_blob_compaction_time|Sampler
ID_PERFORM_LOCK_COMPACTION_TIME|perform_lock_compaction_time|Sampler
ID_PERFORM_MAJOR_BLOB_COMPACTION_TIME|perform_major_blob_compaction_time|Sampler
ID_PERFORM_MAJOR_LOCK_COMPACTION_TIME|perform_major_lock_compaction_time|Sampler
ID_PROCESS_BLOB_REQUESTS_TIME|process_blob_requests_time|Sampler
ID_PROCESS_LOCK_REQUESTS_TIME|process_lock_requests_time|Sampler
ID_STATS_UPDATE_TIME|stats_update_time|Sampler
ID_TOTAL_HOST_STORE_SIZE|total_host_store_size|Gauge
ID_TOTAL_HOST_WAL_SIZE|total_host_wal_size|Gauge
ID_TOTAL_RESIDENT_BLOB_COUNT|total_resident_blob_count|Gauge
ID_TOTAL_RESIDENT_BLOB_SIZE|total_resident_blob_size|Gauge
ID_UNCOMPRESSED_BLOB_SIZE|uncompressed_blob_size|Sampler
ID_UNLOCK_TIME|unlock_time|Sampler