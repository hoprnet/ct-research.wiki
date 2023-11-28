<!-- ![app-structure-netwatcher-and-postman-focus](images/app-structure/netwatcher-and-postman-focus.png) -->

### Global purpose


### Functionalities 
Multiple identical instances needs to run simultaneously. Each of them have no idea of the others existing. They all perform the same tasks:
- execute tasks stored in a message queue (send messages to peers)
- generate tasks in a message queue (store successful/unsuccessful tasks)

### Definition of operation
The sending of messages is handles by, what is called in the app, a `Postman`. A single task is assigned to it: sending 1 hop messages.
This task is defined as a method, `send_1_hop_message`.

This method while send `count` number of messages from the node that is attached, to itself, through a given `peer_id`. It first tries to retrieve its own node address, to verify that the node credentials are correct and that the node is accessible. Then theres two possible paths:
- node is not available &rarr; the Postman redirect the task to a different one, attached to another node.
- node is available &rarr; `Postman` initiate the sending of messages. If, while sending messages, something go wrong (connection to the node is lost, connection to the peer is lost, something else), the remaining message that are to be sent are redirected trough a new task to another node.

After finishing sending messages (send all expected messages successfully, only some of them, or even no message delivered), a task is generated in a queue that goes to the `PLACEHOLDER`. This tasks contains the state of the message delivery. This task, once handled, will store the status of the message sending in the `rewardTable`.