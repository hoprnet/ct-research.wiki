This page contains pseudo-code that describes how an `Aggregator` works, and it's relations to the other elements of the dApp.

## Global purpose
The `Aggregator` is a python single python instance that will gathers all the peers seen by the NetWatchers and save this list in a postgreSQL db. It act as a Master in a K8s architecture.

By design, the NetWatchers are going to see some common peers. The purpose of this instance is to create a list of all nw that sees the same peer, and this for all peers. The aggregator instance needs to keep a list of all nw instance connected so than if, when sending rewards, a nw instance dies, an other can handle de message distribution

The `Aggregator` acts as a REST server which creates routes to receive NetWatchers available-peer-lists and expose metrics for monitoring. It solves NW-Peer conflicts based on a custom algorithm. It is connected to a DB on GCP to store metrics received from the NWs.

Only one instance is running at the same time. A backup instance will take-over if necessary.

## Functionality requirements 
- runs continuously with as little interruptions as possible
- provide HTTP POST route for receiving data (Authentication not necessary, as firewall can block traffic from outside)
- waits for NetWatcher to send their updated list
- sorts nw instance connected to each peer(may be based on smallest latency)
- writes in `metricDB` the list of peers, their NetWatcher IPs, and various metrics (values will be mocked until DB is ready)
  
The Aggregator instance will not know how many NetWatcher's instances are deployed. This means that its lifecycle needs to be at least 2 times slower than NetWatcher's lifecycle.

## Unit tests 
- test execution logic of the Aggregator while receiving data
- test writing in the database

## Implementation snippets
 
### Logic for breaking connection conflicts
- create list of unique peers (`[0x12, 0xFA, 0x55, ...]`) from gathered lists
- for each peer in unique list
    - extract all occurrences of this peer from the gathered lists with associated metrics
    - sort the occurrence based on metric (f.e. latency)

```python
def list_unique_peers(all_peers: list of (nw_id, peer_id, metric)):
    unique_peers = [peer for nw, peer, metric in all_peers]
    return set(unique_peers)

def break_conflicts(unique_peer_list: list of peer_id, all_peers: list of (nw_id, peer_id, metric)):
    list_for_db = []

    for unique_peer in unique_peer_list:
        occurrences = {nw: metric for nw, peer, metric in all_peers if unique_peer == peer}
        ordered_occ = order_occurences(occurrences) # logic to define. Latency ?
        list_for_db.append([unique_peer, ordered_occ, ordered_occ.metric]

    return list_for_db
```

### HTTP implementation
Usage of [Sanic](https://sanic.dev/en/) library for its scalability and asynchronous non-blocking i/o.

### Load balancing logic
Here is the first version of the algorithm responsible of load balancing (executed by Aggregator).

1. Create `peer_list` for netwatchers
1. Compute number of NW for each peer
1. Sort peers by inverse NW count
1. for each peer:
    1. choose the NWs with shortest list 
    1. if only one selected NW -> select this NW
    1. else -> select the NW with the lowest latency 
    1. add peer to corresponding `peer_list[NW]`

#### Example
Let say after gathering informations on the network by some NW instances, latency measures result in this table:
| | p0 | p1 |  p2 |  p3 |  p4 |  p5 |  p6 |  p7 |  p8 |
|-|-|-|-|-|-|-|-|-|-|
| NW 0 | 91 | 101 | 22 | 108 | | 12 | 78 | 108 | |
| NW 1 | 102 | 32 | | | 48 | 4 | 141 | | 17 |
| NW 2 | 17 | 54 | 23 | | 47 | 201 | 41 | 42 | 19 |
| NW 3 | 90 | | | 101 | 109 | | 41 | 30 | 8 |
| NW 4 | 101 | 79 | | | | | | | |

1. `peer_list`

```python
peer_list= {
"nw0": [],
"nw1": [],
"nw2": [],
"nw3": [],
"nw4": [],
}
```

2. Number of NW for each peer

| p0 | p1 |  p2 |  p3 |  p4 |  p5 |  p6 |  p7 |  p8 |
|-|-|-|-|-|-|-|-|-|
| 5 | 4 | 2 | 2 | 3 | 3 | 4 | 3 | 3 | 

3. Sort peers by inverse count
`p2 -> p3 -> p4 -> p5 -> p7 -> p8 -> p1 -> p6 -> p0`

4. For each peer...
     - p2: nw0 or nw2. 
         - `len(peer_list[nw0]) == len(peer_list[nw2])` 
         - lowest latency with nw0 
         - `peer_list[nw0].append(p2)`
     - p3: nw0 or nw3. 
         - `len(peer_list[nw0]) > len(peer_list[nw3])` -> `peer_list[nw3].append(p3)`
     - p4: nw1, nw2 or nw3.
         - `len(peer_list[nw1]) == len(peer_list[nw2]) < len(peer_list[nw3])`
         - latency with nw2 < latency with nw3
         - `peer_list[nw2].append(p4)`
     - and so on...

This steps will generate this 1-to-1 match between NW and peers:
```
- p0 : nw0
- p1 : nw4
- p2 : nw0
- p3 : nw3
- p4 : nw2
- p5 : nw1
- p6 : nw2
- p7 : nw3
- p8 : nw1
```

We can then do the exact same job, except we exclude the above matching pairs from the table up-above. This will result in a second list of match that can be used as nw replacement in case of the first one failing.
When running this algorithm 3x, we obtain the following list of netwatchers:
```
- p0: [nw0, nw4, nw3]
- p1: [nw4, nw1, nw0]
- p2: [nw0, nw2]
- p3: [nw3, nw0]
- p4: [nw2, 1nw, nw3]
- p5: [nw1, nw0, nw2]
- p6: [nw2, nw3, nw1]
- p7: [nw3, nw2, nw0]
- p8: [nw1, nw3, nw2]
```

