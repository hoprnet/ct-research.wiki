This page contains pseudo-code that describes how an `Aggregator` works, and it's relations to the other elements of the dApp.

## Global purpose
The `Aggregator` is a python single python instance that will gathers all the peers seen by the NetWatchers and save this list in a postgreSQL db. It act as a Master in a K8s architecture.

The purpose of this instance is to create a set of unique peers that are currently visible by all the peers. By design, the NetWatchers are going to see some common peers. The aggregator instance needs to break the common peers conflicts so that each peer is answering to only one Netwatcher.

## Functionality requirements 
- runs continuously with as little interruptions as possible
- provide HTTP POST route for receiving data (Authentication not necessary, as firewall can block traffic from outside)
- waits for NetWatcher to send their updated list
- breaks connection conflicts (may be based on smallest latency)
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
    - only keep the occurrence that fulfills a specified metric condition (f.e. min(latency))

```python
def list_unique_peers(all_peers: list of (nw_id, peer_id, metric)):
    unique_peers = [peer for nw, peer, metric in all_peers]
    return set(unique_peers)

def break_conflicts(unique_peer_list: list of peer_id, all_peers: list of (nw_id, peer_id, metric)):
    conflicts_free = []

    for unique_peer in unique_peer_list:
        occurrences = {nw: metric for nw, peer, metric in all_peers if unique_peer == peer}
        selected = keep_best_from(occurrences) # logic to define. Latency ?
        conflicts_free.append([selected.nw, unique_peer, selected.metric]

    return conflicts_free
```

### HTTP implementation
```python
import requests

url = 'aws.randomroute.hoprnet/ct/financial_distribution/aggregator/send_list'
json_object = {'peer_list': [[0xF4, 121ms], [0xA9, 54ms]]}

x = requests.post(url, json=json_object)

print(x.text)
```

        

