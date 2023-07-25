### Logic
Here is the first version of the algorithm responsible of load balancing (executed by Aggregator).

1. Create a dictionary to link peer and connected `Netwatcher`s (starts empty)
1. Create a dictionary to link `Netwatcher`s and the number of peer associated (starts empty)
1. Compute number of `Netwatcher` for each peer
1. Sort peers by inverse connected `Netwatcher`s count
1. for each peer:
    1. pick all the `Netwatcher`s for which the number of associated peer is the smallest
    1. if only one `Netwatcher` is selected &rarr; select this `Netwatcher`
    1. else &rarr; select the `Netwatcher` with the lowest latency 
    1. add `Netwatcher` to the corresponding key (peer) in the first dictionary
    1. increase by 1 the number of peer associated with the selected `Netwatcher`

### Example
Let say after gathering informations on the network by some NW instances, latency measures result in this table:
| | p0 | p1 |  p2 |  p3 |  p4 |  p5 |  p6 |  p7 |  p8 |
|-|-|-|-|-|-|-|-|-|-|
| nw0 | 91 | 101 | 22 | 108 | | 12 | 78 | 108 | |
| nw1 | 102 | 32 | | | 48 | 4 | 141 | | 17 |
| nw2 | 17 | 54 | 23 | | 47 | 201 | 41 | 42 | 19 |
| nw3 | 90 | | | 101 | 109 | | 41 | 30 | 8 |
| nw4 | 101 | 79 | | | | | | | |

1. `peer_list`

```python
nw_peer_dict = {
   "nw0": [],
   "nw1": [],
   "nw2": [],
   "nw3": [],
   "nw4": [],
}
```

2. Number of NW for each peer

| peer | p0 | p1 |  p2 |  p3 |  p4 |  p5 |  p6 |  p7 |  p8 |
|-|-|-|-|-|-|-|-|-|-|
| count | 5 | 4 | 2 | 2 | 3 | 3 | 4 | 3 | 3 | 

3. Sort peers by inverse count
`p2 -> p3 -> p4 -> p5 -> p7 -> p8 -> p1 -> p6 -> p0`

4. For each peer...
     - p2: nw0 or nw2. 
         - `len(nw_peer_dict[nw0]) == len(nw_peer_dict[nw2])` 
         - lowest latency with nw0 
         - `nw_peer_dict[nw0].append(p2)`
     - p3: nw0 or nw3. 
         - `len(peer_list[nw0]) > len(nw_peer_dict[nw3])` -> `nw_peer_dict[nw3].append(p3)`
     - p4: nw1, nw2 or nw3.
         - `len(nw_peer_dict[nw1]) == len(nw_peer_dict[nw2]) < len(nw_peer_dict[nw3])`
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