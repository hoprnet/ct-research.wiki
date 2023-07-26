### Current version: v7.0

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

The interaction between those modules and services is provided down below. Also, a more [detailed one](App-structure-v6.0) is available.
![ct-app-storage-location_simple](https://github.com/hoprnet/ct-research/assets/61140535/6136fb41-1808-4dc7-aa92-1851f0789700)

### History
- [v1.0](App-structure-v1.0)
- [v2.0](App-structure-v2.0): *First inputs and propositions from Tino*
- [v3.0](App-structure-v3.0): *Added a queue from ct instances and `EconomicHandler` to deals with undelivered messages*
- [v4.0](App-structure-v4.0): *Added subgraph that allows us to establish the link between the safe address and the safe staking amount*
- [v5.0](App-structure-v5.0): *Added the AggTrigger that triggers every Xhours the Aggregator to store its data in the metricTable* 
- [v6.0](App-structure-v6.0): *Added the `Postman`s as sidecar to HOPRd nodes*
- [v7.0](App-structure-v7.0): *Changed `nw_id` to `node_address`*