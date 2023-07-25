![simple_agg_alpha](https://github.com/hoprnet/ct-research/assets/61140535/23e6e6af-d1d0-4393-a5b7-5ed715461849)

### Global purpose
The `Aggregator` is a Python module that will gathers all the peers seen by the `Netwatcher`s and save the aggregated list in a postgreSQL table.

By design, the `Netwatcher`s are going to see some common peers. The purpose of this instance is to create a list of all NW that sees the same peer, and this for all peers. The `Aggregator` instance needs to keep a list of all NW instances connected so that if, when sending rewards, a NW instance dies, an other can handle the message distribution.

The `Aggregator` acts as a REST server which creates routes to receive `Netwatcher`s available-peer-lists and expose metrics for monitoring. It solves NW-Peer conflicts based on a custom algorithm. It is connected to a DB on GCP to store metrics received from the NWs.

Only one instance is running at the same time. A backup instance will take-over if necessary.

### Functionalities 
- runs continuously with as little interruptions as possible
- provide HTTP POST route for receiving data (Authentication not necessary, as firewall can block traffic from outside)
- waits for `Netwatcher`s to send their updated list
- sorts NW instance connected to each peer based on smallest latency
- writes in `metricTable` the list of peers, their `Netwatcher` IPs, and some metrics
  
The `Aggregator` instance will not know how many `Netwatcher`s' instances are deployed.

