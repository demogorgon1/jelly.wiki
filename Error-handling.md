## Overview

_Jelly_ uses exceptions to report errors to the application. Unless a method or function is declared with the ```noexcept``` specifier, you should be prepared that it might throw a ```jelly::Exception::Code```. These are uint32_ts into which some information has been encoded:

* Error: This identifies a unique place in the code where an error condition can occur. 
* Context: Can be used to infer how we got to the place in the code where the error occurred. Usually this will identify the _jelly_ method or function that was called by the application.
* RequestType: If the error happened while processing a request, this identifies the type.
* LogFingerprint: When an error occurs (and an exception is thrown), a log line will be generated with extra information about what happened. The _log fingerprint_ can be used to find log lines associated with a ```jelly::Exception::Code```.

See the [jelly::Exception](https://demogorgon1.github.io/jelly/Exception_8h.html) namespace for details.

If an error happens while processing a request (for example an I/O error), the exception is caught internally and the ```jelly::Exception::Code``` is returned to the application after the request has been flagged as completed. This can be transferred to game server that originated the request where it can emit its own log line about the incident. This allows error traceability between different processes on the network. 

## Error list

Id|Category|Description
:-|:-|:-
FILE_READ_RANDOM_FAILED_TO_READ|DISK_READ|Failed to read data from random access file.
FILE_READ_RANDOM_FAILED_TO_READ_HEADER|DISK_READ|Failed to read header from random access file.
FILE_READ_RANDOM_HEADER_MISMATCH|DISK_READ|Random access file opened has a bad header.
FILE_READ_STREAM_FAILED_TO_READ|DISK_READ|Failed to read data from file read stream.
FILE_READ_STREAM_FAILED_TO_READ_HEADER|DISK_READ|Failed to read header from file read stream.
FILE_READ_STREAM_HEADER_MISMATCH|DISK_READ|File read stream opened has a bad header.
FILE_WRITE_STREAM_FAILED_TO_FLUSH|DISK_WRITE|Failed to flush file write stream.
FILE_WRITE_STREAM_FAILED_TO_WRITE|DISK_WRITE|Failed to write data to file write stream.
NOT_ENOUGH_AVAILABLE_SPACE_FOR_BACKUP|DISK_AVAILABLE_SPACE|Not enough available space to start backup.
FILE_WRITE_STREAM_FAILED_TO_OPEN|DISK_CREATE_FILE|Failed to create a file stream for writing.
STORE_WRITER_RENAME_FAILED|DISK_CREATE_FILE|Failed to rename created store from temporary to target name.
FAILED_TO_GET_BLOB_READER|DISK_OPEN_FILE|Blob was supposed to be in a store that doesn't exist.
FILE_READ_RANDOM_FAILED_TO_OPEN|DISK_OPEN_FILE|Failed to open file for random access.
FILE_READ_STREAM_FAILED_TO_OPEN|DISK_OPEN_FILE|Failed to open file read stream.
BACKUP_FAILED_COMPACTION|BACKUP|Something went wrong during compacting store to be backed up.
BACKUP_FAILED_TO_CREATE_DIRECTORY|BACKUP|Failed to create backup directory.
BACKUP_FAILED_TO_CREATE_HARD_LINK|BACKUP|Failed to create hard link to backed up store.
BACKUP_FAILED_TO_CREATE_PREV_FILE|BACKUP|Failed to create a file to store name of previous backup in incremental backup chain.
NOTHING_TO_BACKUP|BACKUP|No data available for backup.
COMPACTION_FAILED_TO_OPEN_OUTPUT_STORE|COMPACTION|Failed to create compacted store.
COMPACTION_IN_PROGRESS|COMPACTION|Tried to perform compaction on a store that is currently being compacted.
MAJOR_COMPACTION_IN_PROGRESS|COMPACTION|Major compaction already in progress.
ZSTD_BUFFER_COMPRESSION_FAILED|COMPRESSION|Failed to ZSTD compress a buffer.
ZSTD_BUFFER_TOO_LARGE_TO_COMPRESS|COMPRESSION|Trying to ZSTD compress a too large buffer.
ZSTD_STREAM_FAILED_TO_CREATE_COMPRESSOR|COMPRESSION|Failed to initialize ZSTD stream compression.
ZSTD_STREAM_FAILED_TO_FLUSH|COMPRESSION|Failed to flush ZSTD stream compression.
ZSTD_STREAM_FAILED_TO_WRITE|COMPRESSION|Failed to write to ZSTD stream.
ZSTD_BUFFER_DECOMPRESSION_FAILED|DECOMPRESSION|Failed to ZSTD decompress a buffer.
ZSTD_BUFFER_INVALID|DECOMPRESSION|Not a valid ZSTD buffer.
ZSTD_BUFFER_TOO_LARGE_TO_UNCOMPRESS|DECOMPRESSION|Unable to decompress ZSTD buffer as result would be too large. Buffer might be corrupted or not a ZSTD buffer.
ZSTD_STREAM_FAILED_TO_CREATE_DECOMPRESSOR|DECOMPRESSION|Failed to initialize ZSTD stream decompression.
ZSTD_STREAM_FAILED_TO_READ|DECOMPRESSION|Failed to read from ZSTD stream.
FAILED_TO_DELETE_ALL_FILES|SYSTEM|Host was requested to delete all files, but was unable to search for files to delete in the root directory.
FAILED_TO_DELETE_WAL|SYSTEM|Failed to delete WAL from root directory.
FAILED_TO_ENUMERATE_FILES|SYSTEM|Error occured while finding store and WAL files in root directory.
FAILED_TO_GET_AVAILABLE_DISK_SPACE|SYSTEM|Failed to get available disk space in path.
FAILED_TO_GET_LATEST_BACKUP|SYSTEM|Failed to get information about the latest backup.
FAILED_TO_GET_MEMORY_INFO|SYSTEM|Failed to get current memory usage information.
FAILED_TO_GET_STORE_INFO|SYSTEM|Failed to enumerate information about stores in root directory.
FAILED_TO_GET_TOTAL_DISK_USAGE|SYSTEM|Failed to enumerate all files in root directory to determine total disk usage.
FILE_LOCK_FAILED_TO_OPEN|SYSTEM|Failed to open named lock.
FILE_LOCK_ALREADY_LOCKED|CONFIGURATION|Named lock has already been acquired. Probably some other node process already running with same node id.
INTERVAL_OUT_OF_BOUNDS|CONFIGURATION|Parsed interval string is out of bounts. Must be equal to or shorter than 2^32 seconds.
INVALID_BOOL|CONFIGURATION|Failed to parse invalid bool string.
INVALID_CHARACTER_IN_FILE_PREFIX|CONFIGURATION|Invalid character encountered in file prefix.
INVALID_COMPRESSION_METHOD|CONFIGURATION|Invalid compression method.
INVALID_INTERVAL|CONFIGURATION|Failed to parse invalid interval string.
INVALID_SIZE|CONFIGURATION|Failed to parse invalid size string.
INVALID_UINT32|CONFIGURATION|Failed to parse invalid uint32 string.
PATH_IS_EMPTY|CONFIGURATION|Unable to get file name from path as path is empty.
PATH_TOO_LONG|CONFIGURATION|Store or WAL path is too long.
SIZE_STRING_TOO_LONG|CONFIGURATION|Unable to create size string as it would be too long.