![simple_agg_alpha](https://github.com/hoprnet/ct-research/assets/61140535/23e6e6af-d1d0-4393-a5b7-5ed715461849)

The `AggTrigger` frequently triggers the Aggregator to send its content to the DB.

Only one instance is running at the same time. A backup instance will take-over if necessary.

### Definition of operation

The `AggTrigger` runs constantly. An asynchronous loop keeps the instance alive. Once every 2h, it makes a request to the `Aggregator` to the `aggregator/to_db` endpoint. This request triggers the `Aggregator` to send the computed list of peers to the database.