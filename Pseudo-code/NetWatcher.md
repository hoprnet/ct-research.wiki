This page contains pseudo-code that describes how a `NetWatcher` works, and it's relations to the other classes.

## Global purpose
`NetWatcher` is a python class with a HOPRd node attached. It act as a pod in a K8s architecture.

The purpose of this instance is to ping all the available peers around it, gather some metrics that could help to analyse the network, and create channels between each visible peer and itself.

## Functionality requirements 
Multiple identical instances needs to run simultaneously and does the following tasks:
- `gather_peers()` and retrieves (at least) the connection latency
- opens channels to its connected peer
- every XXmin, its peer list is transmitted to the Aggregator, and the list is wiped out.
- watch a Celery Queue and execute tasks stored there

## Unit tests 
- test execution logic