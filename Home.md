# P2P-Sync

P2P-Sync is a library for distributed file synchronising and sharing. It is a refined version of [Hive2Hive](https://github.com/Hive2Hive/Hive2Hive). For the underlying functionality to build the P2P network, this library
depends on [TomP2P](https://github.com/tomp2p/TomP2P).

# Architecture
This library uses multiple components to build the actual file synchronisation and sharing functionality. Each component
is maintained in its own repository:

* [Commons](https://github.com/p2p-sync/commons)
* [Persistence Layer](https://github.com/p2p-sync/persistence)
* [Versioning Layer](https://github.com/p2p-sync/versions)
* [Event Aggregation Layer](https://github.com/p2p-sync/aggregator)
* [Network Layer](https://github.com/p2p-sync/network)
* [Core](https://github.com/p2p-sync/sync) (this repository)
* [End-User Client](https://github.com/p2p-sync/client)

