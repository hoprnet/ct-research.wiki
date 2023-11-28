<!-- ![app-structure-netwatcher-and-postman-focus](images/app-structure/netwatcher-and-postman-focus.png) -->

### Global purpose
WIP

### Functionalities 
Multiple identical instances needs to run simultaneously. Each of them have no idea of the others existing. They all perform the same tasks:
- gathers peers and retrieves (at least) the connection latency
- opens channels to its connected peer
- sends its peer list to the `Aggregator` via an HTTP POST request
- send the node xDai balance to the `Aggregator` via an HTTP POST request
- implements a channel management strategy for opening and closing channels 

### Definition of operation
WIP