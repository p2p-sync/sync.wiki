# Synchronisation Background Task

To resolve possible sync inconsistency amongst clients, a background task should synchronise the folder with all clients.

## Step by Step Procedure

1. Elect a master client
2. The elected master client fetches all object stores from all own clients
3. Merge object stores
4. Fetch missing files
5. Send merged object store to all other clients
6. All other clients check their object stores for differences and fetch missing files from the client which sent the merged object store (since only he will have all files present)

### 1. Elect a master client
Each client which reaches the end of the synchronisation background task interval, stops the event aggregator.
If no election request is received yet, the client sends a request to all clients that he will try to elect a master. After notifying all other clients, he then selects the highest PeerId as provisional master.

The client sends then an request to the selected master and asks him to synchronise the object store. A master can deny such a request which will cause the client to select the client having the next lower id as provisional master. These steps are repeated until a client accepts the request. If no client accepts the request, the original client will elect himself as master.

After finding a master, the client sends an electionChoiceMade request to all clients.

### 2. The elected master client fetches all object stores from all own clients
As a next step. the elected master (notified by the electionChoiceMade request), starts to fetch all object stores from the other clients.

### 3. Merge Object Stores
Once all other object stores are retrieved, the master can merge them.

### 4. Master: Clean Up Object Store
After merging the object stores, the master will compare his own object store with the merged one, and delete all files he should have deleted, and fetches all files he should have been downloaded before. If a fetch of a missing file is not possible from one client (e.g. the other client deleted a file in the synchronised folder while synchronising), the file is marked as deleted and removed from the masters disk.

### 5. Notify Clients about Result
After cleaning up his own synchronised folder, the master sends the merged object store to all clients.

### 6. Slaves: Clean Up Object Store
All other clients will start to clean up their state of the synchronised folder after having received the result of the master. Since only the master is guaranteed to have all files, each will request the files at the master client.