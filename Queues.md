![simple_queue_alpha](https://github.com/hoprnet/ct-research/assets/61140535/5faee2d0-6497-4333-8d98-e97b3761c907)

### Global purpose
The purpose of message queues is to distributes messages (or tasks in our case) from one part of the structure to another. This is done in a way that the `Worker` (the one that execute the task) does not need to know the `Producer` (the one that created a task), and vice versa.

In our structure, queues have two specific use-cases:
 - The `EconomicHandler` is the producer, `Postman`s are the workers. This queue is used to give instructions to the `Postman`s on how many messages to send to which peer in order for it to receive its expected rewards.
 - The `Postman`s nodes are producers. This queue is used to store the result of each message sending in a database's table.

### `EconomicHandler` &rarr; `Postman`