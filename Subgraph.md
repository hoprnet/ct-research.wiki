Subgraphs are used in different ways in the `ctdapp`.

#### Allocations on mainnet: `hopr-allocations`

#### Allocations on gnosis: `hopr-allocations---gnosis`

#### HOPR on mainnnet: `hopr---mainnet`

#### HOPR on gnosis: `hopr-on-gnosis`

#### wxHOPR transactions: `subgraph-wxhopr-txs`

The `Core` module regularly checks what is the amount of fundings each of the managed nodes' safe received to distribute CT. This is done in order to estimate the amount of rewards people claimed thanks to CT operation.
This amount is defined as the funds sent to CT nodes' safes, minus the remaining stake of each node (safe stake + total outgoing channel balance).

#### Channels: `hopr-channels`

#### Nodes on Dufour: `hopr-nodes-dufour`

For each peer in the network, its eligibility is confirmed by going through multiple filters, among which we can find the total stake. Total stake is calculated as followed: outgoing channels funds, plus stake in safe divided by the number of node associated to the node. The safe's stake and the number of node associated to the same safe are the informations gathered by the subgraph.

#### Stake in safes: `hopr-stake-all-seasons`
