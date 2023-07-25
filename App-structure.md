### Current state (v6.0)

The current state of the app's structure is made of many different modules, all implemented in Python. Also, a bunch of services are used to store or convey information. 
Here's a list of the active modules:
- Netwatcher
- Aggregator
- AggregatorTrigger
- EconomicHandler
- The chosen communication standards differs from module to module.

Here's a list of the services used by the app:
- database storage
- message queues
- HTTP requests

The interaction between those modules and services is provided here. Also, a more [detailed one](App-Structure-v6.0) is available.
![ct-app-storage-location_simple](https://github.com/hoprnet/ct-research/assets/61140535/6136fb41-1808-4dc7-aa92-1851f0789700)


### Details

#### [Aggregator](Aggregator) and [AggTrigger](AggTrigger)

The Aggregator acts as a REST server which creates routes to receive NetWatchers available-peer-lists and expose metrics for monitoring. It solves NW-Peer conflicts based on a custom algorithm. It is connected to a DB on GCP to store metrics received from the NWs.

The AggTrigger frequently (2-3 times slower than NWs' pace) triggers the Aggregator to send its content to the DB.

Only one instance of both of them is running at the same time. Backup instances will take-over if necessary.

#### [EconomicHandler](EconomicHandler)

This instance is looking at the current network state (connected peers from DB, peers from subgraph) and calculate the rewards frequently (~4x a day) for all peers based on a distribution model (param file).

It will generate tasks for NWs to send messages, and handle incoming tasks from NWs.

Only one instance at a time is running, but a backup instance will take-over if necessary.

#### [Queues](Queues)
The EconomicHandler &rarr; NetWatcher queue is used to dispatch the tasks for sending messages to peers.

The NetWatcher &rarr; EconomicHandler queue is used to dispatch the status of tasks after (in)completion for further table storing.

#### [Netwatcher](NetWatcher)
Those instances are identical and running simultaneously. Each of them is attached to a HOPR Node and gathers informations about peers in the network. They transmit detected peers to the Aggregator frequently (pace depends on node capacity) through HTTP POST requests. 

They open payment channels to available nodes, and the funds for these channels are controlled by the safe that manages the NWs.

They send 1HOP messages to peers based on the estimated reward for each peer.

The number of instances depends on how many messages are to be sent and the throughput of each node. By default number of instances is set to 4.

#### [Subgraph](Subgraph)
Used to link safe ids and total stake

#### [Database and tables](Database-and-tables)

#### Parameter file
Contains the economic model: equations and parameters (e.g. budget)

#### CSV file
Contains a list of safe-id and expected rewards. Used for airdroping tokens instead of distributing via the NWs

### History
- [v1.0](App-Structure-v1.0)
- [v2.0](App-Structure-v2.0): *First inputs and propositions from Tino*
- [v3.0](App-Structure-v3.0): *Added a queue from ct instances and `EconomicHandler` to deals with undelivered messages*
- [v4.0](App-Structure-v4.0): *Added subgraph that allows us to establish the link between the safe address and the safe staking amount*
- [v5.0](App-Structure-v5.0): *Added the AggTrigger that triggers every Xhours the Aggregator to store its data in the metricTable* 
- [v6.0](App-Structure-v6.0): *Added the `Postman`s as sidecar to HOPRd nodes*