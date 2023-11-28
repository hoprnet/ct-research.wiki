### Current version: v0.7.0

The current state of the app's structure is made of many different modules, all implemented in Python. Also, a bunch of services are used to store or convey information. 
Here's a list of the active modules:
- [Netwatcher and Postman](Netwatcher-and-Postman)
- [Aggregator](Aggregator)
- [AggregatorTrigger](AggTrigger)
- [EconomicHandler](EconomicHandler)

Here's a list of the services used by the app:
- [Database storage](Database-and-tables)
- [Message queues](Message-queues)
- HTTP requests
- [Subgraph](Subgraph)

The interaction between those modules and services is provided down below. Also, a more [detailed one](App-structure-v7.0) is available.
![app-structure-overview](images/app-structure/overview.png)

### History
- [v0.1.0](App-structure-v0.1.0)
- [v0.2.0](App-structure-v0.2.0): *First inputs and propositions from Tino*
- [v0.3.0](App-structure-v0.3.0): *Added a queue from ct instances and `EconomicHandler` to deals with undelivered messages*
- [v0.4.0](App-structure-v0.4.0): *Added subgraph that allows us to establish the link between the safe address and the safe staking amount*
- [v0.5.0](App-structure-v0.5.0): *Added the AggTrigger that triggers every Xhours the Aggregator to store its data in the metricTable* 
- [v0.6.0](App-structure-v0.6.0): *Added the `Postman`s as sidecar to HOPRd nodes*
- [v0.7.0](App-structure-v0.7.0): *Changed `nw_id` to `node_address`*