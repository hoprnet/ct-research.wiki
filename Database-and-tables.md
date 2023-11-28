<!-- ![simple_db_table_alpha](https://github.com/hoprnet/ct-research/assets/61140535/c8f858d9-8402-4403-b1c3-5dc0ab1c5653)
![app-structure-database-and-tables-focus](images/app-structure/database-and-tables-focus.png) -->


A single table is used in this app, and is called `rewardTable.

This table contains the result of the messages distributions. These results are defined in tasks that are created by the `Postman`.
The content of this table is composed of the following fields:
- `id`: autogenerate unique entry ID
- `peer_id`: the address of the peer that was subject to message distribution
- `node_address`: the node that sends the message to the peer
- `expected_count`: the number of messages that should have been sent through the peer
- `effective_count`: the number of messages sent through the peer
- `status`: the status of the messages delivery
- `timestamp`: the epoch at which the first task was executed