This page contains pseudo-code that describes how an `Aggregator` works, and it's relations to the other elements of the dApp.

## Global purpose
The `Aggregator` is a python single python instance that will gathers all the peers seen by the NetWatchers and save this list in a postgreSQL db. It act as a Master in a K8s architecture.

The purpose of this instance is to create a set of unique peers that are currently visible by all the peers. By design, the NetWatchers are going to see some common peers. The aggregator instance needs to break the common peers conflicts so that each peer is answering to only one Netwatcher.

## Functionality requirements 
- runs continuously without interruption
- waits for NetWatcher to send their updated list
- breaks connection conflicts (may be based on smallest latency)
- writes in `metricDB` the list of peers, their NetWatcher IPs, and various metrics (values will be mocked until DB is ready)
  

## Unit tests 
- test execution logic of the Aggregator while receiving data
- test writing in the database