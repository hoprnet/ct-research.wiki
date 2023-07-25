This page contains pseudo-code that describes how a queues are defined, and their relations with the other elements of the app.

### TL;DR
The EconomicHandler &rarr; Netwatcher queue is used to dispatch the tasks for sending messages to peers.

The Netwatcher &rarr; EconomicHandler queue is used to dispatch the status of tasks after (in)completion for further table storing.