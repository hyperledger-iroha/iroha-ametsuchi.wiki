Ametsuchi consists of two separate components, which are unified in a single interface. 

# 1. TX store

It is a storage for all transactions. Basically it consists of two main files:

- **File 1** - append-only file, which stores records in format `| length | bytes[length] |`. Consider it as a on-disk linked-list.
- **File 2** - append-only file, which contains offsets to records in **File 1**. All records inside have the same length (8 bytes). It makes iteration over **File 1** easy and efficient, providing random access iterator.

> TODO

# 2. World State View (WSV)

World State View is a reflection of current state of a ledger. If you apply all transactions saved in TX store in order, you will get WSV. 

>TODO

# Ametsuchi interface

- `append([TX])` -- user is able to append one or multiple transactions. Each transaction will be applied to WSV and TX store. This is a blocking call.
  - ametsuchi makes a checkpoint (last consistent state).
  - atomically applies new transactions one-by-one to both components (tx store and wsv),  and calculates new merkle root of block and global merkle root.
  - returns new global merkle root to the user
- `commit()` -- after consensus, iroha makes this call to apply and save transactions to ledger.
- `revert()` -- in case of any troubles last transactions can be discarded by this command. New state of TX Store and WSV will be the same as at last checkpoint.

> TODO