![app-structure-aggtrigger-focus](images/app-structure/aggtrigger-focus.png)

The `AggTrigger` frequently triggers the Aggregator to send its content to the DB.

Only one instance is running at the same time. A backup instance will take-over if necessary.

### Definition of operation

The `AggTrigger` runs constantly. An asynchronous loop keeps the instance alive. Every 2h, it makes a request to the `Aggregator` to the `aggregator/to_db` endpoint. This request triggers the `Aggregator` to send the computed list of peers to the database.