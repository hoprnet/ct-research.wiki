The first version of the ct-app is only concerned with a stable (i.e. the ct-app is running 24/7) distribution of wxHOPR tokens among **node runners** according to the budget that will be provided by the HOPR Association. In essence, the first version of the ct-app has the sole purpose to replace the rewards node runners earn through the current staking season (staking season 7/8).

### What the ct-app does

- Run in semi-automated mode: This mode will output a csv file containing the information needed to perform reward airdrops. 
- Run in fully-automated mode: This mode will distribute rewards using 1 HOP messages. 
- The ct-app will exclusively use 1 HOP messages (send back to the host) to distribute messages.
- The ct-app sends messages according to the [economic model](Economic-model)

### What the ct-app doesn't do

- Substitute rewards for users who have staked in Season 7/8 but are not running a node. Not everyone will have the opportunity to enter the network as access is permissioned. 
- Measurement of latency, privacy, or bandwidth aspects of the monte rosa production network. 
- The ct-app will not take the underlying request distribution strategy over 1 HOP messages of RPCh into account other than the total volume distributed. For example, if the demand for RPCh is high, the ct-app will be able to reduce its output.

### Extra functionalities documentation
- [Handling of task interruption](Handling-of-task-interruption)
- [Strategy for channel funding](Strategy-for-channel-funding)