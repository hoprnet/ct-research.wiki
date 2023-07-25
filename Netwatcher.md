This page contains pseudo-code that describes how a `NetWatcher` works, and it's relations to the other classes.

## Global purpose
`NetWatcher` is a Python module acting as a side-car to a `hoprd-node`.

The purpose of this instance is to ping all the available peers around it, gather some metrics that could help to analyse the network, and create channels between each visible peer and itself.

Many instances are running simultaneously. Each of them is attached to a HOPR Node and gathers informations about peers in the network. They transmit detected peers to the Aggregator frequently (pace depends on node capacity) through HTTP POST requests. 

They open payment channels to available nodes, and the funds for these channels are controlled by the safe that manages the NWs.

They send 1HOP messages to peers based on the estimated reward for each peer.

The number of instances depends on how many messages are to be sent and the throughput of each node. By default number of instances is set to 4.


## Functionality requirements 
Multiple identical instances needs to run simultaneously. Each of them have no idea of the others existing. They all perform the same tasks:
- `gather_peers()` and retrieves (at least) the connection latency
- opens channels to its connected peer
- every `param_delay` minutes, its peer list is sent to the Aggregator via HTTP POST request, and the list is wiped out.
- implements a channel management strategy for opening and closing channels 
- implements a funding strategy to fund open channels
- execute tasks stored in a Celery Queue (send messages to peers)
- generate tasks in a Celery Queue (store successful/unsuccessful tasks)

## Unit tests 
- test execution logic
- test react to Celery queue's tasks
- test create Celery tasks
