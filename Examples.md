## Reading and writing a blob
In this example we'll just create a single blob node and ignore locking and unlocking, to make everything as simple as possible.

## Locking and unlocking
As discussed elsewhere, if you have multiple game servers using the same database, they need to acquire an exclusive lock on a blob (key) before reading or writing to it.
In this example we'll have a lock node instead of a blob node and you'll notice how similar they are. All the housekeeping is thw same, they just provide different types of requests.