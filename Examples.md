## Reading and writing a blob
In this example we'll create a single blob node and, to make everything as simple as possible, ignore locking and unlocking.

## Locking and unlocking
As discussed elsewhere, if you have multiple game servers using the same database, they need to acquire an exclusive lock on a blob (key) before reading or writing to it.
In this example we'll create a lock node instead of a blob node and you'll notice how similar they are. All the housekeeping is the same, they merely provide different types of requests.