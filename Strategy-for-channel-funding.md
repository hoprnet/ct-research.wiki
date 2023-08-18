### Token used for funding

Nodes need two types of tokens in order to operate. First, nodes need `xDai` which is the native token of the `gnosis_chain` (`dufour environment` smart contracts are deployed on gnosis chain). Nodes need `xDai`, for example, to pay for transaction fees in order to redeem tickets. Second, nodes need `wxHOPR` to fund payment channels. These funds are used to pay nodes in tickets for relaying messages. 

### CT-app funding requirements

- `Netwatcher` nodes as well as the `Economic_handler` node use `xDai` to pay for transaction fees. `Netwatcher` nodes require more `xDai` as the `Economic_handler`node as they perform more actions that require smart contract interactions, like the opening of payment channels. Nevertheless, the `Economic_handler` needs `xDai` as it must at least announce itself to the network on-chain once.
- `Postman/Netwatcher` nodes require `wxHOPR` as payment channels to 1-HOP relay nodes must be funded at all times. The reason is that sending messages to reward 1-HOP relay nodes are taking from the funds of the outgoing channel from the `Postman` node to the relay node. If a channel runs out of funds messages cannot be sent.

### Why we need a funding strategy 

We need an auto-funding strategy for funding payment channels with `wxHOPR` as the `ct-app` must maintain a large number of payment channels. Therefore, manual monitoring of the channel balances and manual funding is impossible. We start with manual funding of nodes with `xDai` for the following two reasons. First, our nodes are not expected to consume much `xDai` due to the low transaction fees on `gnosis_chain`. Second, we are able to monitor all of our nodes and trigger alarms in case nodes should run out of balance. However, in future iterations we should also think of a strategy to auto-fund nodes with `xDai` as the number of nodes that we control might grow to a number that is not managable anymore.     

### Funding strategy

- Prefered strategy: This strategy is the preferred auto-funding strategy as it offers more security: https://github.com/hoprnet/hoprnet/issues/5180 However, this strategy is not in scope for `providence`.
- Alternative strategy: We will set the `allowance` of the safe that manages the `ct-app` nodes to the maximum. Nodes will take `wxHOPR` on demand from the safe. Therefore, payment channels will never run out of funds. However, this strategy has a higher security risk as we cannot set a threshold for nodes as described in the `prefered strategy`. That is, someone with root access to one of the ct nodes can take as many funds from the safe as needed.     