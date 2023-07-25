The first version of the incentive-app is only concerned with a stable (i.e. the incentive-app is running 24/7) distribution of wxHOPR tokens among **node runners** according to the budget that will be provided by the HOPR Association. In essence, the first version of the incentive-app has the sole purpose to replace the rewards node runners earn through the current staking season (staking season 7/8).

### What the incentive-app will do 

- run in semi-automated mode: This mode will output a csv file containing the information needed to perform reward airdrops. 
- run in fully-automated mode: This mode will distribute rewards using 1 HOP messages. 
- The incentive-app will exclusively use 1 HOP messages (send back to the host) to distribute messages.
- The incentive-app sends messages according to the [Economic Model](wiki/Financial-distribution-strategy)

### What the incentive-app will not do

- Substitute rewards for users who have staked in Season 7/8 but are not running a node. Not everyone will have the opportunity to enter the network as access is permissioned. 
- Measurement of latency, privacy, or bandwidth aspects of the monte rosa production network. 
- The incentive-app will not take the underlying request distribution strategy over 1 HOP messages of RPCh into account other than the total volume distributed. For example, if the demand for RPCh is high, the incentive-app will be able to reduce its output.