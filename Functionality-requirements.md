## What the ct-dApp will do 

The first version of the ct-dApp is only concerned with a stable (i.e. ct-dApp is running 24/7) distribution of wxHOPR tokens among **node runners** according to the budget that will be provided by HOPR. In essence, the first version of the ct-dApp has the sole purpose to replace the rewards node runners earn through the current staking season (staking season 7/8). 

## What the ct-dApp will not do

- Substitute rewards for users who have staked in Season 7/8 but are not running a node. Not everyone will have the opportunity to enter the network as access is authorized. Rewarding the set of users who have stake and not running a node is up to discussion and could be in scope for the **backup plan**. 
- Measurement of privacy, latency, or bandwidth aspects of the monte rosa production network. 
- The first version will not take ticket pricing considerations of RPCh into account. RPCh will use direct messages only on 28 August 2023. Therefore, the business case of RPCh (optimize pricing of requests) and the business case of the ct-dApp (substituting staking rewards) are independent of each other. However, the ct-dApp must choose a "reasonable" ticket price to avoid the situation where the network is unusable for other applications build on top of hopr.
- ct-dApp instances will not communicate with each other. I.e. they will be deployed independently following the same strategy.  This point needs to be discussed as it has implications for the [financial distribution strategy](wiki/Financial-distribution-strategy)

## Key variables available to implement the first version of the ct-dApp (promised by the core-team) 

- A link between a node's peer_id and the safe staking address on the hoprd-api level. This will allow us to link a node's peer_id to its stake, therefore, designing a the [financial distribution strategy](wiki/Financial-distribution-strategy) based on stake. 
- We will be able to implement a custom channel management strategy according to our needs (i.e. we do not need to rely on a default strategy).
-  We will be able to set and change the global price per ticket to adjust the financial distribution based on the capacity the ct-dApp will be able to output.

## Features of the ct-dApp (implementation plan) 

1. [ ] **Ping** 
    - [x] the ct-dApp pings each node and verifies that a given node is still available 
    - [x] only tries to ping peers that are available in theory (quality >= 0.2) 
    - [ ] determines a set of available nodes and outputs this as a metric to grafana 
    - [ ] determines a set of unavailable nodes and outputs this as a metric to grafana

2. [ ] **Channel Management Strategy** 
    - [ ] open a payment channel to each node in the set of available nodes determined by **Ping** (opening a channel takes about 5 minutes)
    - [ ] create a set of nodes with open payment channels and output as a metric to grafana  
    - [ ] create a set of nodes where the opening of a payment channel failed and output as a metric to grafana 
    - [ ] fund the channel with amount **X**

3. [ ] **Sending Strategy** 
- The ct-dApp will exclusively use 1 HOP messages (send back to the host) to distribute messages. 1 HOP gives us maximum control which is crucial for the first instance of the ct-dApp. 
- We loop messages back to the host of the ct-dApp instance to check on the app level whether messages arrived at the relay node or not. We will verify this On-Chain using Dune to correlate dApp level measurements and on chain activity.
- The ct-dApp sends messages according to a probability distribution determined by the[financial distribution strategy](wiki/Financial-distribution-strategy)

4. [ ] [Financial Distribution Strategy](wiki/Financial-distribution-strategy)
- The ct-dApp links peer_id's with safe staking addresses using the payment channel topology endpoint. 
- The probability to issue a message to a peer_id will depend on that peer's stake
- The strategy should incentivize running multiple nodes (i.e disincentives large stakes put on a single node). For example, this can be achieved by using a concave payout function to determine the probability distribution.   
- The strategy should disincentivize low staking amounts (e.g. this can be imposed by a minimum stake requirement per channel)
- The strategy must be adjustable to multiple running instances of the ct-dApp

5. [ ] **Funding Strategy**
- The ct-dApp needs to be funded continuously. I.e. the ct-dApp can never run out of funds. 

6. [ ] **DevOps Requirements** 
    - [ ] [Centralized monitoring](https://github.com/hoprnet/ct-research/issues/22)
    - [ ] [Create a containerized testing environment](https://github.com/hoprnet/ct-research/issues/23)
    - [ ] [Create a staging environment](https://github.com/hoprnet/ct-research/issues/24)
    - [ ] [Have a static number of instances automatically deployed from a selected branch](https://github.com/hoprnet/ct-research/issues/25)
    - [ ] [Create Alerts](https://github.com/hoprnet/ct-research/issues/27)
    - [ ] [Centralized logging](https://github.com/hoprnet/ct-research/issues/28)

7. [ ] **Backup Plan** 
    - [ ] [Implement a backup plan](https://github.com/hoprnet/ct-research/issues/37)

## Definition of DONE

- A 24/7 running instance (multiple instances) of the ct-dApp
- The ct-dApp is able to substitute the rewards of the current staking season, therefore, hopr does not rely on airdrops