### Logic
Here is the first version of the algorithm responsible of load balancing (executed by Aggregator).

1. Create a dictionary to link peer and connected `Netwatcher`s (starts empty)
1. Compute number of `Netwatcher` for each peer
1. Sort peers by inverse connected `Netwatcher`s count
1. For each peer:
    1. pick all the `Netwatcher`s for which the number of associated peer is the smallest
    1. if only one `Netwatcher` is selected &rarr; select this `Netwatcher`
    1. else, select the `Netwatcher` with the lowest latency 
    1. add `Netwatcher` to the corresponding key (peer) in the dictionary

We can then do the exact same job again, except we exclude the matching pairs from the input data. This will result in a second list of match that can be used as `Netwatcher` backups in case of the first one failing.

### Example
Let say after gathering informations on the network by some NW instances, latency measures result in the following table. An empty cell means no connection between the respective peer and `Netwatcher`.
| | p0 | p1 |  p2 |  p3 |  p4 |  p5 |  p6 |  p7 |  p8 |
|-|-|-|-|-|-|-|-|-|-|
| nw0 | 91 | 101 | 22 | 108 | | 12 | 78 | 108 | |
| nw1 | 102 | 32 | | | 48 | 4 | 141 | | 17 |
| nw2 | 17 | 54 | 23 | | 47 | 201 | 41 | 42 | 19 |
| nw3 | 90 | | | 101 | 109 | | 41 | 30 | 8 |
| nw4 | 101 | 79 | | | | | | | |

#### Dictionary to link peer and connected `Netwatcher`s
```python
nw_peer_dict = {
   "nw0": [],
   "nw1": [],
   "nw2": [],
   "nw3": [],
   "nw4": [],
}
```

#### Number of NW for each peer
| peer | p0 | p1 |  p2 |  p3 |  p4 |  p5 |  p6 |  p7 |  p8 |
|-|-|-|-|-|-|-|-|-|-|
| count | 5 | 4 | 2 | 2 | 3 | 3 | 4 | 3 | 3 | 

#### Sort peers by inverse count
`p2 -> p3 -> p4 -> p5 -> p7 -> p8 -> p1 -> p6 -> p0`

#### For each peer...
- p2: is connected to nw0 and nw2. 
    - number of peers associated with nw0 and nw2 is the same (0)
    - latency with nw0 is lower than with nw2
    - nw0 is selected &rarr; `nw_peer_dict[nw0].append(p2)`
- p3: is connected to nw0 and nw3. 
    - number of peers associated with nw3 is smallest than with nw0
    - nw3 is selected &rarr; `nw_peer_dict[nw3].append(p3)`
- p4: is connected to nw1, nw2 and nw3.
    - number of peers associated with nw1 and nw2 are smaller than with nw3
    - latency with nw2 is lower than with nw3
    - nw2 is selected &rarr; `nw_peer_dict[nw2].append(p4)`
- and so on...

This will fill the `nw_peer_dict` dictionary. By reversing the dictionary, it will generate this 1-to-1 match between peer and a `Netwatcher`: 

*p0 &rarr; nw0, p1 &rarr; nw4, p2 &rarr; nw0, p3 &rarr; nw3, p4 &rarr; nw2, p5 &rarr; nw1, p6 &rarr; nw2, p7 &rarr; nw3, p8 &rarr; nw1*

#### Multiple iterations of the algorithm
When running this algorithm 3x, we obtain the following peer-`Netwatcher`s pairs:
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