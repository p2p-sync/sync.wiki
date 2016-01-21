# Sharing Concept - Shared Folder

## Overview

* [Sharers having Write Permissions](https://github.com/p2p-sync/sync/wiki/Sharing-Concept---Shared-Folder#sharers-having-write-permissions)
* [Sharers having Read Permissions](https://github.com/p2p-sync/sync/wiki/Sharing-Concept---Shared-Folder#sharers-having-read-permissions)
* [Identifying files](https://github.com/p2p-sync/sync/wiki/Sharing-Concept---Shared-Folder#identifying-files)
  * [Structure of ObjectStore](https://github.com/p2p-sync/sync/wiki/Sharing-Concept---Shared-Folder#proposed-structure-of-the-objectstore)
  * [Sharing Uniquely Identified Files](https://github.com/p2p-sync/sync/wiki/Sharing-Concept---Shared-Folder#sharing-files-which-are-uniquely-identified)

## Scenario
The following scenario should use as an example whereas `Client1` resp. `Client2` belong to different users.
The shared folders are called `sharedWithMe` resp. `sharedWithMe2` to illustrate that these are different on each client. Finally, they will be called the same on all clients.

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

## Sharers having Write Permissions
This section only applies to sharers with write permissions.

**Sharing a file**

* Owner-Side: Add sharer to `sharedWith` list in ObjectStore. Propagate a CreateEvent in the `sharedWithMe`-folder to the new user.
* Sharer-Side: Whenever a file is shared (e.g. Client1 shares the file `sharedFile.txt` with Client2), the shared copy is created in the `sharedWithMe` folder (e.g. `sharedWithMe2`). 

**Updating a shared file on the owner side**

* Owner-Side: Modifying a shared file results in adjusting the modify event path for all sharers to `sharedWithMe/<file>`.
* Sharer-Side: Update the file 

**Updating a shared file on the sharer side**
* Owner-Side: Map modify event from sharer to correct file in own object store 
* Sharer-Side: Update file

**Deleting a shared file**

* Owner-Side: Propagate the delete event after modifying the path to `sharedWithMe/<file>`.
* Sharer-Side: Delete the file in the `sharedWithMe`-folder

**Moving a file on the owner side**

* Moving the whole shared folder (root shared folder)
  * Owner-Side: Propagate move event to all own clients. Do not propagate the event to sharers
  * Sharer-Side: No notification about a move
* Moving inside the shared folder
  * Owner-Side: Propagate move event to all clients, incl. sharers
  * Sharer-Side: Move the file inside the shared folder
* Moving away from the shared folder
  * Owner-Side: Move the file from the shared folder away. Propagate a delete event to all sharers
  * Sharer-Side: Delete the file from the `sharedWithMe` folder
* Moving into a shared folder
  * Owner-Side: Move the file into the shared folder. File/Dir gets the same sharing properties as its parent. Propagate a `CreateEvent` to all sharers, if necessary.
  * Sharer-Side: Create the file for the incoming request

**Moving a file on the sharer side**

* Moving the whole shared folder (root shared folder)
  * Owner-Side: No notification 
  * Sharer-Side: Move the shared folder, only propagate move event to own clients
* Moving inside the shared folder
  * Owner-Side: Move the file
  * Sharer-Side: Move the file. Send `MoveEvent` to all clients, incl. sharers
* Moving away from the shared folder
  * Owner-Side: Map move event to correct file. Remove all sharers from the file in the ObjectStore
  * Sharer-Side: Move file to own (i.e. not shared) directory
* Moving into a shared folder
  * Owner-Side: Receives the create event. Create the file.
  * Sharer-Side: Move file into the shared folder. It gets the same permissions as the parent directory. Propagate `MoveEvent` to own clients but a `CreateEvent` for the sharers.



## Sharers having Read Permissions
This section applies to sharers having only read permissions

**Updating a shared file on the owner side**
* Owner-Side: Modifying a shared file results in adjusting the modify event path for all sharers to `sharedWithMe/<file>`.
* Sharer-Side: Update the file (only if hash is equal, ignore incoming changes for changed files on read-only sharers)

**Updating a shared file on the sharer side**
* Owner-Side: Ignore update
* Sharer-Side: Update the file 

**Deleting a shared file**

* Owner-Side: Ignore delete
* Sharer-Side: Delete the file in the `sharedWithMe`-folder

**Moving a file on the owner side**

* Owner-Side: Propagate move event to all own clients. Do not propagate the event to sharers
* Sharer-Side: No notification about a move

**Moving a file on the sharer side**

* Owner-Side: Ignore move
* Sharer-Side: Move file to own (i.e. not shared) directory


## Identifying files
Since files are not stored on the same path on the owner's side and the sharer's side, files must be uniquely identified. Add the identification of the file to the object store:

**Current Structure of the ObjectStore**
```json

{
  "relative": "SomeHash",
  "relative/path": "SomeOtherHash",
  "relative/path/to": "SomeOtherHashToo",
  "relative/path/to/the": "SomeHashOfTheDir",
  "relative/path/to/the/file.txt": "someHashOverTheContent"
}

```

### Proposed Structure of the ObjectStore

Use a combination of two Maps:

* **`Map<Key1, Value>` and `Map<Key2, Value>`**: Use two different maps, having `Key1` the path to the object (as before) and `Key2` an unique identifier for the file. Updates to the ObjectStore will result in updates in two different Maps and redundant data will be stored.
* **`Map<Key1, Key2>` and `Map<Key2, Value>`**: Use two different maps, having `Key1` the path to the object (as before) and `Key2`an unique identifier for the file. Updates to the path (i.e. `Key1`) will result only in updates of one Map. Updating the unique identifier will not be necessary.

Using such a data structure for the object store, files can change their paths but will still be mapped to the correct value (i.e. the object's information, such as sharers, versions, etc):

**`Map<Key1, Key2>`**
```json
{
  "relative": "UUID1",
  "relative/path": "UUID2",
  "relative/path/to": "UUID3",
  "relative/path/to/the": "UUID4",
  "relative/path/to/the/file.txt": "UUID5"
}

```

**`Map<Key2, Value>`**
```json
{
  "UUID1": "hashToObject",
  "UUID2": "hashToObject",
  "UUID3": "hashToObject",
  "UUID4": "hashToObject",
  "UUID5": "hashToObject"
}

```

### Sharing files which are uniquely identified
Each client maintains the first map, i.e. the information which path belongs to which unique file (UUID) and does not share this information but with his user's clients. Adding, modifying, moving and deleting files will happen as before, i.e. sending `CreateEvent`, `ModifyEvent`, `MoveEvent` and `DeleteEvent` to each other.

* **Adding a sharer**: Send a `ShareElementEvent` to one of the other user's client, containing the UUID of the file. This file is created in the `sharedWithMe` folder. Chunks can be requested by sending `SharedChunkRequest`s containing the UUID of the file.
* **Moving a file on the owner side**: The file is moved on the owner's clients (as before), no event is sent to other users' clients. 
* **Moving a file on the sharer side**: The file is moved, no events are propagated to the original owner.
* **Deleting a file**: The file is removed and a `DeleteSharedElementRequest` is sent to all clients, incl. sharers. 

By such an isolation of any filesystem's structure of different users, maintaining consistency will become much easier. Only the creation, modification and deletion of files have to be propagated to other users. Due to the identification with unique identifiers, these events are independent of a particular location on the filesystem. Issues with creating large nested folders on the sharer side will therefore not be present. 


**Id Generation**
To identify the files, we can not just use UUIDs per se, since they must be the same on each client. 



