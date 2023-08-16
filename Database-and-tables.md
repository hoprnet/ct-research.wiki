![simple_db_table_alpha](https://github.com/hoprnet/ct-research/assets/61140535/c8f858d9-8402-4403-b1c3-5dc0ab1c5653)


The database used in this app is mainly composed of two tables: the `metricTable` and the `rewardTable`.

### `metricTable`
This table contains the links between peers (nodes in the wild) with nodes (node deployed for the app), along with their latency and some other metrics. The data composing this table is the following:
- `id`: autogenerate unique entry ID
- `peer_id`: the address of a peer in the wild
- `node_addresses`: the list of nodes, sorted based on a [custom algorithm](https://github.com/hoprnet/ct-research/wiki/Aggregator-load-balancing), that has pinged the peer at least once
- `timestamp`: when the data has been added to the database table

### `rewardTable`
This table contains the result of the messages distributions. These results are defined in tasks that are created by the `Postman`.
The content of this table is composed of the following fields:
- `id`: autogenerate unique entry ID
- `peer_id`: the address of the peer that was subject to message distribution
- `node_address`: the node that sends the message to the peer
- `expected_count`: the number of messages that should have been sent through the peer
- `effective_count`: the number of messages sent through the peer
- `status`: the status of the messages delivery
- `timestamp`: the epoch at which the first task was executed