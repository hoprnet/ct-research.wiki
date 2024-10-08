<!-- ![simple_db_table_alpha](https://github.com/hoprnet/ct-research/assets/61140535/c8f858d9-8402-4403-b1c3-5dc0ab1c5653)
![app-structure-database-and-tables-focus](images/app-structure/database-and-tables-focus.png) -->

Two tables are used by the `Core` module: `SendMessages` and `RelayedMessages`.

#### SendMessages table

This table contains statistics on sent message. The table is composed of the following columns:
- `id`: autogenerate unique entry ID
- `relayer`: `PeerId` of the node that relayed messages
- `count`: the amount of messages sent since last entry
- `timestamp`: the epoch at which the entry has been added to the table

#### RelayedMessages table

This table contains statistics on sent message. The table is composed of the following columns:
- `id`: autogenerate unique entry ID
- `relayer`: `PeerId` of the node that relayed messages
- `sender`: `PeerId` of the node that send the messages to the relayer
- `count`: the amount of messages relayed since last entry
- `timestamp`: the epoch at which the entry has been added to the table