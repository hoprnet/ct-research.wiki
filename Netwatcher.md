![simple_agg_alpha](https://github.com/hoprnet/ct-research/assets/61140535/23e6e6af-d1d0-4393-a5b7-5ed715461849)

### Global purpose
`Netwatcher` is a Python module acting as a side-car to a `hoprd-node`.

The purpose of this instance is to ping all the available peers around it, gather some metrics that could help to analyse the network, and create channels between each visible peer and itself.

Many instances are running simultaneously. Each of them is attached to a HOPR Node and gathers informations about peers in the network. They transmit detected peers to the Aggregator as fast as possible through HTTP POST requests. 

They open payment channels to available nodes, and the funds for these channels are controlled by the safe that manages the NWs.

They send 1HOP messages to peers based on the estimated reward for each peer.

The number of instances depends on how many messages are to be sent and the throughput of each node. By default number of instances is set to 4.


### Functionalities 
Multiple identical instances needs to run simultaneously. Each of them have no idea of the others existing. They all perform the same tasks:
- gathers peers and retrieves (at least) the connection latency
- opens channels to its connected peer
- sends its peer list to the `Aggregator` via an HTTP POST request
- implements a channel management strategy for opening and closing channels 
- execute tasks stored in a message queue (send messages to peers)
- generate tasks in a message queue (store successful/unsuccessful tasks)