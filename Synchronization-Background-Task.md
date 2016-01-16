# Synchronisation Background Task

To resolve possible sync inconsistency amongst clients, a background task should synchronise the folder with all clients.

## Step by Step Procedure

1. Elect a master client
2. The elected master client fetches all object stores from all own clients
3. Merge object stores
4. Fetch missing files
5. Send merged object store to all other clients
6. All other clients check their object stores for differences and fetch missing files from the client which sent the merged object store (since only he will have all files present)