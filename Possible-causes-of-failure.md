### App modules

What if ...
- ... a `Netwatcher` goes down after transmitting informations to the `Aggregator` ? 
    - The `EconomicHandler` will generate tasks that will stay forever in the queue &rarr; [#193](https://github.com/hoprnet/ct-research/issues/193)

- ... the `Aggregator` goes down ?
- ... the `EconomicHandler` goes down ?

### App service
What if ...
- ... the database goes down ?
- ... the message broker goes down ?
