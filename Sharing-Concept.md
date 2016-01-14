# Sharing Concept

```

Client 1
========

|- dir11
|  |
|  |- innerDir11
|  |
|  |- innerDir12
|     |
|     |- file.txt
|     |- sharedFile.txt (shared with Client2)
|
|- sharedWithMe1



Client 2
=======

|- dir21
|  
|
|- sharedWithMe2
   |
   |- sharedFile.txt (shared from Client1)

```

### Sharing a file

* Owner-Side: Add sharer to `sharedWith` list in ObjectStore.
* Sharer-Side: Whenever a file is shared (e.g. Client1 shares the file `sharedFile.txt` with Client2), the shared copy is created in the `sharedWithMe` folder (e.g. `sharedWithMe2`). 

### Updating a shared file on the owner side

* Owner-Side: Modifying a shared file results in adjusting the modify event path for all sharers to `sharedWithMe/<file>`.
* Sharer-Side: Update the file 

### Updating a shared file on the sharer side
* Owner-Side: Map modify event from sharer to correct file in own object store (TODO: How?)
* Sharer-Side: Update file

### Deleting a shared file

* Owner-Side: Propagate the delete event after modifying the path to `sharedWithMe/<file>`.
* Sharer-Side: Delete the file in the `sharedWithMe`-folder

### Moving a file on the owner side

* Owner-Side: Propagate move event to all own clients. Do not propagate the event to sharers
* Sharer-Side: No notification about a move

### Moving a file on the sharer side

* Owner-Side: Map move event to correct file (TODO: How?). Remove all sharers from the file in the ObjectStore
* Sharer-Side: Move file to own (i.e. not shared) directory