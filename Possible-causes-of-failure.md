### App modules

What if ...
- ... a `Netwatcher` goes down after transmitting informations to the `Aggregator` ? 
    - The `EconomicHandler` will generate tasks that will stay forever in the queue &rarr; [#193](https://github.com/hoprnet/ct-research/issues/193)

- ... the `Aggregator` goes down ?
    - The `Netwatcher` will receive `Error 500` back after transmiting peer list and xDai balance.
    - Old data in the database is still accessible for the `EconomicHandler` to do his job

- ... the `EconomicHandler` goes down ?

### App services

What if ...
- ... the database goes down ?
    - `Aggregator` can't send new network information in the database anymore
    - `EconomicHandler` can't access the db, thus blocking the creation of tasks 

- ... the message broker goes down ?
