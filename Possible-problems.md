### dApp structure
- What if a `Netwatcher` goes down after transmitting informations to the `Aggregator` ? The `EconomicHandler` will generate tasks that will stay forever in the queue &rarr; #193 