- open channels that are not used are not affecting CPU usage nor memory consumption. Neither the opening or closing of a payment channel affects the performance of a node. However, open payment channels can be used by other nodes in order to use our node as a relay node. This certainly affects CPU usage. Therefore, we should think of a reasonable strategy to close payment channels. 
- core implemented a strategy to batch redeem tickets. This means multiple tickets can be redeemed at once at the price of one ticket (~51k in gas fees).
- the winning probability will be a hard coded parameter at launch 
- the ticket price will be flexible but controlled by the HOPR Association. So if it changes we will be aware of it. We can manually change the ticket price in the `parameters.json` file for example. Alternatively, we would need to program a seperate subgraph to get this information. 
- Payment channels will be funded automatically and we can track the current status about this feature here:  https://github.com/hoprnet/hoprnet/issues/5180

### Rotsee SC contracts:
```
{
      "environment_type": "staging",
      "indexer_start_block_number": 29690361,
      "addresses": {
        "channels": "0x77C9414043d27fdC98A6A2d73fc77b9b383092a7",
        "module_implementation": "0x32863c4974fBb6253E338a0cb70C382DCeD2eFCb",
        "network_registry": "0x15a315E1320cFF0de84671c0139042EE320CE38d",
        "network_registry_proxy": "0x20559cbD3C2eDcD0b396431226C00D2Cd102eB3F",
        "node_safe_registry": "0x4F7C7dE3BA2B29ED8B2448dF2213cA43f94E45c0",
        "node_stake_v2_factory": "0x791d190b2c95397F4BcE7bD8032FD67dCEA7a5F2",
        "token": "0xD4fdec44DB9D44B8f2b6d529620f9C0C7066A2c1",
        "ticket_price_oracle": "0x442df1d946303fB088C9377eefdaeA84146DA0A6",
        "announcements": "0x7257fbdcbC81a37F8C830Deb8DD3b715f1D1BBa5"
      }
}
```