![simple_queue_alpha](https://github.com/hoprnet/ct-research/assets/61140535/5faee2d0-6497-4333-8d98-e97b3761c907)

### Global purpose
The purpose of message queues is to distributes messages (or tasks in our case) from one part of the structure to another. This is done in a way that the `Worker` (the one that execute the task) does not need to know the `Producer` (the one that created a task), and vice versa.

In our structure, queues have two specific use-cases:
 - The `EconomicHandler` is the producer, `Postman`s are the workers. This queue is used to give instructions to the `Postman`s on how many messages to send to which peer in order for it to receive its expected rewards.
 - The `Postman`s nodes are producers. This queue is used to store the result of each message sending in a database's table.

### `EconomicHandler` &rarr; `Postman`
In this communication, the `Postman` defines the task that it is able to execute. As we have many identical `Postman` instances referencing the same task in the queue broker (RabbitMQ), having exactly the same task name each time would break the concurrency feature that queues enable. To avoid this, each task is dynamically given a unique name on execution, based on the node that it is connected to. Also, all `Postman` instances are listening to a different queue, so that no confusion can be made between instances.

The task's content that `Postman` defines is the following:
- access a node given the API `URL` and `ACCESS-TOKEN`
- if the node is not available, generate a task to send the messages from a different node
- otherwise, send a bunch of message, using the API, through a peer and back to the sender 
- if an error occurs while sending messages, generate a task to send the remaining messages from a different node 

### `Postman`&rarr; `...`