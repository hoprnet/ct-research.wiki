<!-- ![app-structure-netwatcher-and-postman-focus](images/app-structure/netwatcher-and-postman-focus.png) -->

### Global purpose
This module is manages the nodes used for distribution. Also, it gathers informations from node, subgraph (for safe status and NFTs) and topology, merge them, and apply economic model before distribution.

### Functionalities 
Only one instance of `Core` is running. Among it's task, we can find:
- manage CT nodes
- gather detected peers
- retrieve peers safes balances through a subgraph call
- retrieve NFT holders through a subgraph call
- retrieve ticket price
- apply economic model
- distribute rewards

All of this is done in a asynchronous way.