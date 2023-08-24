![simple_nw_alpha](https://github.com/hoprnet/ct-research/assets/61140535/876ac61e-3a8c-4d38-8035-65ee2d9a76a4)
![app-structure-netwatcher-and-postman-focus](images/app-structure/netwatcher-and-postman-focus.png)

### Global purpose
`Netwatcher` is a Python module acting as a side-car to a `hoprd-node`.
The purpose of this instance is to ping all the available peers around it, gather some metrics that could help to analyse the network, and create channels between each visible peer and itself.

Many instances are running simultaneously. Each of them is attached to a HOPR Node and gathers informations about peers in the network. They transmit detected peers to the Aggregator as fast as possible through HTTP POST requests. 

They open payment channels to available nodes, and the funds for these channels are controlled by the safe that manages the NWs.

`Postman` are workers of a message queue. They are also sidecars of some `hoprd-node`s. Actually, for each `hoprd-node`, a `Netwatcher` and a `Postman` is attached. Their sole purpose is to send 1HOP messages using the Python API.

The number of instances depends on how many messages are to be sent and the throughput of each node. By default number of instances is set to 4 for each module.

### Functionalities 
Multiple identical instances needs to run simultaneously. Each of them have no idea of the others existing. They all perform the same tasks:
- gathers peers and retrieves (at least) the connection latency
- opens channels to its connected peer
- sends its peer list to the `Aggregator` via an HTTP POST request
- send the node xDai balance to the `Aggregator` via an HTTP POST request
- implements a channel management strategy for opening and closing channels 
- execute tasks stored in a message queue (send messages to peers)
- generate tasks in a message queue (store successful/unsuccessful tasks)

### Definition of operation
#### Netwatcher
`Netwatcher` is deeply relying on asynchronous tasks. All he does is independent from other inside processes. The pace at which the `Netwatcher` execute his tasks is defined as follows:
- gathering peers is done in the background every 10 minutes
- "as fast as possible", NW pings all the peers
- as soon as a bunch (50) peers have been pinged, those 50 peers are sent to the `Aggregator` (or maximum every 1 hour)
    - if ping is faster than transmission, we replace the last latency measurement by a new one
    - if ping is too slow, a smaller list is sent to the `Aggregator`

After some time, the NW will have a big bunch of reachable peers in a list, associated with their last latency measurements. The pinging process should be completely random so that each peer gets an equal change of being pinged by all NWs.

#### Postman

The sending of messages is handles by, what is called in the app, a `Postman`. A single task is assigned to it: sending 1 hop messages.
This task is defined as a method, `send_1_hop_message`.

This method while send `count` number of messages from the node that is attached, to itself, through a given `peer_id`. It first tries to retrieve its own node address, to verify that the node credentials are correct and that the node is accessible. Then theres two possible paths:
- node is not available &rarr; the Postman redirect the task to a different one, attached to another node.
- node is available &rarr; `Postman` initiate the sending of messages. If, while sending messages, something go wrong (connection to the node is lost, connection to the peer is lost, something else), the remaining message that are to be sent are redirected trough a new task to another node.

After finishing sending messages (send all expected messages successfully, only some of them, or even no message delivered), a task is generated in a queue that goes to the `PLACEHOLDER`. This tasks contains the state of the message delivery. This task, once handled, will store the status of the message sending in the `rewardTable`.